# THIẾT KẾ MÔ HÌNH DOMAIN (AD DS) & REMOTE ACCESS VPN (SSTP)

## 1. Thiết kế mô hình Domain (Active Directory) trong LAN

### Vị trí triển khai & thông số
* **Máy chủ đảm nhiệm:** `AD-DC` đặt tại vùng máy chủ nội bộ **`VLAN 99` (`192.168.99.20/24`)**.
* **Tên miền nội bộ (Domain):** `corp.local`
* **Dịch vụ tích hợp:** Active Directory Domain Services (AD DS) + Internal DNS Server.

### Cấu trúc tổ chức & luồng phân giải DNS
1. **Tổ chức OU (Organizational Units) & Tài khoản:**
   * Phân chia OU theo đúng 4 phân vùng người dùng trong hạ tầng mạng: `OU-TECH`, `OU-HR`, `OU-FIN`, `OU-SALE` và `OU-SERVERS`.
   * Tạo tài khoản người dùng (User) và nhóm bảo mật (Security Group) theo phòng ban để phân quyền truy cập tài nguyên trên `INTERNAL-SRV` (`192.168.99.10`) và cấp quyền quay số VPN từ xa.
2. **Phân giải DNS nội bộ & Forwarders:**
   * Trên **DHCP Server 1 & 2**, tham số `DNS Server` cấp cho các VLAN người dùng (`10, 20, 30, 40`) được trỏ về **`192.168.99.20`** thay vì trỏ thẳng ra DNS Internet.
   * Khi máy trạm truy vấn bản ghi nội bộ (ví dụ `dc.corp.local`, `srv.corp.local`), `AD-DC` phản hồi trực tiếp giúp PC **Join Domain** và xác thực Kerberos/NTLM thành công.
   * Khi máy trạm truy cập tên miền ngoài Internet, `AD-DC` sử dụng **DNS Forwarders** chuyển tiếp truy vấn ra `8.8.8.53` (thông qua `R-EDGE` thực hiện PAT).

---

## 2. Thiết kế Remote Access VPN qua Internet với SSTP

### Tổng quan giải pháp
* **Giao thức:** **SSTP (Secure Socket Tunneling Protocol)** — đóng gói lưu lượng PPP bên trong kênh mã hóa **SSL/TLS trên cổng TCP 443**.
* **Máy chủ VPN:** `VPN-SSTP` đặt tại **`VLAN 99` (`192.168.99.25/24`)**, đã tham gia domain `corp.local` để xác thực tài khoản người dùng tập trung với `AD-DC`.
* **Dải IP cấp cho VPN Client:** `172.16.50.0/24` (ví dụ cấp động từ `172.16.50.10` đến `172.16.50.50`).

### Lý do lựa chọn SSTP
* **Dễ đi qua NAT & Firewall:** Hoạt động trên cổng **TCP 443** (giống lưu lượng web HTTPS), hạn chế tình trạng bị chặn cổng bởi mạng nhà riêng, quán cà phê hoặc firewall trung gian so với PPTP hay L2TP/IPSec.
* **Bảo mật kênh truyền & xác thực chặt chẽ:** Kênh dữ liệu được mã hóa bằng TLS; client xác thực danh tính VPN Server qua **chứng chỉ số (SSL Certificate)** và xác thực danh tính nhân viên qua **MS-CHAP v2 / EAP** đối chiếu với Active Directory.

---

## 3. Luồng kết nối & định tuyến hai chiều (Remote Client $\leftrightarrow$ LAN)

```text
[REMOTE-CLIENT: 8.8.8.100]
        │  (1) Quay số SSTP tới WAN IP: 203.0.113.2 (TCP 443)
        ▼
[R-ISP: 8.8.8.1 <-> 203.0.113.1]
        │
        ▼
[R-EDGE: 203.0.113.2] ── (2) Port Forwarding TCP 443 -> 192.168.99.25
        │
        ▼
[SW-CORE -> SW-DIST -> SW-ACC-SRV]
        │
        ▼
[VPN-SSTP: 192.168.99.25] ── (3) Bắt tay TLS + Xác thực với AD-DC (192.168.99.20)
        │                     (4) Cấp IP tunnel: 172.16.50.10/24
        ▼
[Tài nguyên nội bộ: INTERNAL-SRV (192.168.99.10) / Các VLAN 10-40]
```

### Chi tiết từng bước xử lý gói tin
1. **Khởi tạo kết nối từ Internet:** `REMOTE-CLIENT` (`8.8.8.100`) mở kết nối SSTP tới địa chỉ IP công cộng `203.0.113.2` (hoặc tên miền phân giải ra IP này) trên cổng **TCP 443**.
2. **Chuyển tiếp cổng tại biên mạng (`R-EDGE`):** `R-EDGE` nhận gói tin tại giao diện WAN `Gi0/0/1` (`203.0.113.2:443`) và áp dụng luật **Static NAT / Port Forwarding** đẩy lưu lượng vào địa chỉ nội bộ `192.168.99.25:443`.
3. **Thiết lập đường hầm TLS & Xác thực:**
   * `VPN-SSTP` gửi chứng chỉ số để client kiểm tra tính tin cậy (tin cậy Root CA đã cài trên máy client).
   * Client gửi thông tin đăng nhập; `VPN-SSTP` chuyển tiếp yêu cầu xác thực tới `AD-DC` (`192.168.99.20`) và kiểm tra quyền truy cập từ xa (Dial-in / NPS Policy).
4. **Cấp IP & Định tuyến chiều đi / chiều về:**
   * Sau khi xác thực thành công, `VPN-SSTP` cấp IP ảo (ví dụ `172.16.50.10`) cho `REMOTE-CLIENT`.
   * **Chiều đi:** Gói tin từ `172.16.50.10` đi trong đường hầm SSTP tới `192.168.99.25`, được giải mã và chuyển tiếp vào mạng LAN tới `INTERNAL-SRV` hoặc các VLAN nội bộ.
   * **Chiều về:** Các thiết bị Layer 3 nội bộ (`SW-DIST1`, `SW-DIST2`, `SW-CORE`) phải có tuyến định tuyến (Static Route hoặc quảng bá qua OSPF) cho mạng **`172.16.50.0/24`** trỏ về `192.168.99.25` để gói tin phản hồi quay lại đúng đường hầm VPN.

---

## 4. Ghi chú phạm vi mô phỏng trên Cisco Packet Tracer
* Trên **Cisco Packet Tracer**, `AD-DC` (`192.168.99.20`) và `VPN-SSTP` (`192.168.99.25`) được mô phỏng bằng `Server-PT` nhằm kiểm chứng kết nối tầng mạng, định tuyến liên VLAN/OSPF, DHCP cấp DNS nội bộ và khả năng thông mạch tới vùng máy chủ `VLAN 99` cũng như cổng WAN `203.0.113.2`.
* Các thao tác hệ điều hành Windows Server (tạo OU/User, Join Domain, cấp chứng chỉ CA và cấu hình RRAS SSTP) được trình bày chi tiết về mặt kiến trúc và luồng xử lý trong tài liệu này.