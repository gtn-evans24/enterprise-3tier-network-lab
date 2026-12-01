# Mô hình mạng doanh nghiệp 3 lớp (3-Tier) kết hợp Domain (AD) & SSTP VPN

Dự án mô phỏng kiến trúc mạng doanh nghiệp phân lớp **Access – Distribution – Core** kết nối ra **Edge / WAN (ISP)**, tích hợp phân tách VLAN, STP, định tuyến liên VLAN (SVI), định tuyến động OSPF (Area 0), cấp phát IP động qua DHCP Relay (mô phỏng Active/Standby), tăng cường bảo mật mạng nội bộ với **DHCP Snooping, Dynamic ARP Inspection (DAI) & Extended ACL**, dịch địa chỉ NAT Overload (PAT), mô hình Domain (`corp.local`) tại `VLAN 99` và giải pháp truy cập từ xa qua Internet bằng **SSTP (TCP 443)**.

## 1. Tóm tắt kiến trúc & tính năng chính
- **Phân lớp mạng:** 5 Access Switch L2 (`2960-24TT`), 2 Distribution Switch L3 (`3560-24PS`), 1 Core Switch L3 (`3560-24PS`), 1 Edge Router (`2911`), 1 ISP Router (`2911`) và các máy chủ/máy trạm phục vụ kiểm thử.
- **Phân tách VLAN & STP:** 5 VLAN nội bộ (`/24`) gồm `VLAN 10` (TECH), `VLAN 20` (HR), `VLAN 30` (FIN), `VLAN 40` (SALE) và `VLAN 99` (SERVERS); sử dụng Trunk 802.1Q và STP để chống vòng lặp Layer 2 trên các đường liên kết dự phòng.
- **Định tuyến:** Inter-VLAN Routing bằng SVI trên Distribution Switch, chạy **OSPF (Area 0)** nội bộ và **Default Route (`0.0.0.0/0`)** trên Edge Router trỏ ra ISP.
- **DHCP & Relay:** 2 DHCP Server (`Active` và `Standby`) đặt tại `VLAN 99`, sử dụng `ip helper-address` trên các SVI để chuyển tiếp gói tin DHCP cho các VLAN người dùng.
- **Bảo mật Layer 2 & Kiểm soát truy cập (ACL):**
  - **DHCP Snooping & DAI (Dynamic ARP Inspection):** Chống giả mạo máy chủ DHCP (Rogue DHCP Server) và chống tấn công giả mạo ARP (ARP Spoofing / Man-in-the-Middle) bằng cách phân tách cổng `trusted` (uplink/server) và `untrusted` (cổng người dùng) kết hợp bảng DHCP Snooping Binding.
  - **Extended ACL phân quyền vùng mạng:** Chặn lưu lượng từ `VLAN 20` (**HR**) và `VLAN 40` (**SALE**) truy cập trực tiếp vào vùng máy chủ `VLAN 99` (**SERVERS**), đồng thời vẫn cho phép các VLAN này lấy IP động qua DHCP Relay và truy cập Internet.
- **NAT / PAT & Dịch vụ:** PAT dịch dải IP nội bộ ra IP WAN `203.0.113.2` để truy cập DNS/Web phía Internet; chuyển tiếp cổng **TCP 443** vào VPN Server.
- **Domain & SSTP VPN:** Mô phỏng Domain Controller (`192.168.99.20`, domain `corp.local`) và VPN Server SSTP (`192.168.99.25`, cấp dải IP VPN `172.16.50.0/24`) cho nhân viên làm việc từ xa qua Internet.

## 2. Tài liệu trong repo
- `docs/01-co-so-ly-thuyet.md`: Cơ sở lý thuyết về 3-Tier, VLAN/Trunk/STP, OSPF, DHCP/Relay, DHCP Snooping & DAI, Extended ACL, AD DS, SSTP VPN và PAT.
- `docs/02-quy-hoach-ip-va-cong.md`: Quy hoạch địa chỉ mạng, bảng cổng kết nối `Fa`/`Gi`/SVI, IP các server và client.
- `docs/03-thiet-ke-domain-sstp-vpn.md`: Thiết kế chi tiết mô hình Domain (`corp.local`) và luồng kết nối Remote Access VPN SSTP.
- `configs/`: Bộ lệnh cấu hình CLI cho từng nhóm thiết bị.
- `testing/test-checklist-and-logs.md`: Danh sách các kịch bản kiểm thử và log xác minh hệ thống.
- `topology/lab-3tier-wan-vpn.pkt`: File mô phỏng trên Cisco Packet Tracer.

## 3. Lưu ý mô phỏng
Trên Cisco Packet Tracer, hệ thống tập trung kiểm chứng kiến trúc phân lớp, chuyển mạch/định tuyến, DHCP Relay, bảo mật Layer 2/Layer 3 (DHCP Snooping, DAI, ACL), NAT/PAT và luồng kết nối tới các máy chủ mô phỏng. Các thành phần **AD DS** và **SSTP VPN** được thể hiện trên sơ đồ, bảng địa chỉ và tài liệu thiết kế luồng hoạt động.