# Mô hình mạng doanh nghiệp 3 lớp (3-Tier) kết hợp Domain (AD) & SSTP VPN

Dự án mô phỏng kiến trúc mạng doanh nghiệp phân lớp **Access – Distribution – Core** kết nối ra **Edge / WAN (ISP)** và mạng ngoài (`SW-ISP`), tích hợp phân tách VLAN, STP, định tuyến liên VLAN (SVI), định tuyến động OSPF (Area 0), cấp phát IP động qua DHCP Relay (mô phỏng Active/Standby), mạng không dây văn phòng (**Access Point**), tăng cường bảo mật mạng nội bộ với **DHCP Snooping, Dynamic ARP Inspection (DAI) & Extended ACL**, dịch địa chỉ NAT Overload (PAT), mô hình Domain (`corp.local`) tại `VLAN 99` và giải pháp truy cập từ xa qua Internet bằng **SSTP (TCP 443)**.

## 1. Tóm tắt kiến trúc & tính năng chính
- **Phân lớp mạng:** 5 Access Switch L2 (`2960-24TT`), 2 Distribution Switch L3 (`3650`), 1 Core Switch L3 (`3650`), 1 Edge Router (`2911`), 1 ISP Router (`2911`), 1 Switch biên ngoài ISP (`SW-ISP`), 1 Access Point (`AP-OFFICE`) và các máy chủ/máy trạm phục vụ kiểm thử.
- **Phân tách VLAN & STP:** 6 VLAN nội bộ (`/24`) gồm `VLAN 10` (TECH), `VLAN 20` (HR), `VLAN 30` (FIN), `VLAN 40` (SALE), `VLAN 50` (WIFI) và `VLAN 99` (SERVERS); sử dụng Trunk 802.1Q và Rapid-PVST+ để chống vòng lặp Layer 2 trên các đường liên kết dự phòng.
- **Mạng không dây văn phòng (Wireless Access Point):** Triển khai `AP-OFFICE` tại tầng Access (đấu nối `SW-ACC-TECH` cổng `Fa0/24` thuộc `VLAN 50`), phát sóng SSID `CORP-OFFICE-WIFI` với bảo mật **WPA2-PSK**, cấp phát IP tự động dải `192.168.50.0/24` qua DHCP Relay cho thiết bị di động/Laptop văn phòng (`WLAN-LAPTOP-1`).
- **Định tuyến:** Inter-VLAN Routing bằng SVI trên Distribution Switch, chạy **OSPF (Area 0)** nội bộ và **Default Route (`0.0.0.0/0`)** trên Edge Router trỏ ra ISP.
- **DHCP & Relay:** 2 DHCP Server (`Active` và `Standby`) đặt tại `VLAN 99`, sử dụng `ip helper-address` trên các SVI để chuyển tiếp gói tin DHCP cho các VLAN người dùng (bao gồm cả `VLAN 50` Wi-Fi).
- **Bảo mật Layer 2 & Kiểm soát truy cập (ACL):**
  - **DHCP Snooping & DAI (Dynamic ARP Inspection):** Chống giả mạo máy chủ DHCP (Rogue DHCP Server) và chống tấn công giả mạo ARP (ARP Spoofing / Man-in-the-Middle) bằng cách phân tách cổng `trusted` (uplink/server) và `untrusted` (cổng người dùng/AP) kết hợp bảng DHCP Snooping Binding.
  - **Extended ACL phân quyền vùng mạng:** Chặn lưu lượng từ `VLAN 20` (**HR**) và `VLAN 40` (**SALE**) truy cập trực tiếp vào vùng máy chủ `VLAN 99` (**SERVERS**); đồng thời áp dụng `ACL-WIFI-POLICY` trên `VLAN 50` cho phép truy vấn DNS nội bộ và ra Internet nhưng chặn truy cập trực tiếp vào dải nội bộ `192.168.0.0/16` và VPN `172.16.50.0/24`.
- **Mạng ngoài / Biên ISP (`SW-ISP`) & NAT / PAT:** Đặt `SW-ISP` phía ngoài `R-ISP` để tập trung kết nối `WEB-SERVER`, `DNS-SERVER` và `REMOTE-CLIENT`; PAT dịch dải IP nội bộ (gồm cả `VLAN 50`) ra IP WAN `203.0.113.2` để truy cập DNS/Web phía Internet; chuyển tiếp cổng **TCP 443** vào VPN Server.
- **Domain & SSTP VPN:** Mô phỏng Domain Controller (`192.168.99.20`, domain `corp.local`) và VPN Server SSTP (`192.168.99.25`, cấp dải IP VPN `172.16.50.0/24`) cho nhân viên làm việc từ xa qua Internet (`REMOTE-CLIENT`).

## 2. Cấu trúc thư mục trong repo
```text
enterprise-3tier-network-lab/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-co-so-ly-thuyet.md
│   ├── 02-quy-hoach-ip-va-cong.md
│   └── 03-thiet-ke-domain-sstp-vpn.md
├── configs/
│   ├── access-switches.txt
│   ├── dist-switches.txt
│   ├── core-switch.txt
│   ├── isp-switch.txt
│   ├── edge-router.txt
│   └── isp-router.txt
├── testing/
│   └── test-checklist-and-logs.md
└── topology/
    └── lab-3tier-wan-vpn.pkt
```

## 3. Lưu ý mô phỏng
Trên Cisco Packet Tracer, hệ thống tập trung kiểm chứng kiến trúc phân lớp, chuyển mạch/định tuyến, Wi-Fi văn phòng (`VLAN 50`), kết nối cụm máy chủ/client ngoài biên qua `SW-ISP`, DHCP Relay, bảo mật Layer 2/Layer 3 (DHCP Snooping, DAI, ACL), NAT/PAT và luồng kết nối tới các máy chủ mô phỏng. Các thành phần **AD DS** và **SSTP VPN** được thể hiện trên sơ đồ, bảng địa chỉ và tài liệu thiết kế luồng hoạt động.