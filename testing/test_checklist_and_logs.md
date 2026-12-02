# KỊCH BẢN KIỂM THỬ & LOG XÁC MINH HỆ THỐNG

## 1. Kiểm thử hạ tầng Chuyển mạch & Định tuyến (VLAN, STP, OSPF)

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | Trạng thái VLAN & Trunk 802.1Q | `SW-ACC-*`, `SW-DIST1/2` | `show vlan brief` / `show interfaces trunk` | Đủ 6 VLAN (`10, 20, 30, 40, 50, 99`); các cổng uplink `Gi0/1–2` ở trạng thái `trunking`. | `[ ]` |
| 1.2 | Cây khung STP & Root Bridge | `SW-DIST1`, `SW-ACC-*` | `show spanning-tree` | `SW-DIST1` giữ vai trò Root Bridge (`priority 4096`); không xảy ra broadcast storm. | `[ ]` |
| 1.3 | Quan hệ láng giềng OSPF | `SW-DIST1/2`, `SW-CORE`, `R-EDGE` | `show ip ospf neighbor` | Trạng thái `FULL/DR` hoặc `FULL/BDR` trên toàn bộ liên kết P2P. | `[ ]` |
| 1.4 | Bảng định tuyến & Default Route | `SW-DIST1/2`, `SW-CORE` | `show ip route` | Học đủ route các VLAN (gồm `192.168.50.0/24`), route VPN `172.16.50.0/24` và tuyến mặc định `O*E2 0.0.0.0/0`. | `[ ]` |

## 2. Kiểm thử DHCP Relay & Cấp phát IP động (Active / Standby)

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2.1 | Cấp phát IP động từ DHCP Active | `PC-TECH`, `PC-HR`, `PC-FIN`, `PC-SALE`, `WLAN-LAPTOP-1` | Chuyển cấu hình IP sang `DHCP` hoặc `ipconfig /renew` | Nhận đúng IP thuộc dải `.50–.149` của từng VLAN (riêng Wi-Fi nhận `192.168.50.x`), đúng Gateway và DNS `192.168.99.20`. | `[ ]` |
| 2.2 | Chuyển đổi dự phòng DHCP Standby | Tắt dịch vụ DHCP trên `DHCP-SRV-1`, bật trên `DHCP-SRV-2` | `ipconfig /release` $\rightarrow$ `ipconfig /renew` trên PC | Client nhận được IP từ pool dự phòng `.150–.249` thông qua `ip helper-address`. | `[ ]` |

## 3. Kiểm thử Mạng không dây Văn phòng (VLAN 50 WIFI & ACL)

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 3.1 | Liên kết sóng Wi-Fi văn phòng | `WLAN-LAPTOP-1`, `AP-OFFICE` | Mở `PC Wireless` trên Laptop, kết nối SSID `CORP-OFFICE-WIFI` (WPA2-PSK) | Biểu tượng sóng kết nối hiển thị từ `WLAN-LAPTOP-1` tới `AP-OFFICE`. | `[ ]` |
| 3.2 | Cấp IP động dải `VLAN 50` qua Wi-Fi | `WLAN-LAPTOP-1` | Chuyển giao diện `Wireless0` sang `DHCP` | Nhận IP thuộc dải `192.168.50.50–.149`, Gateway `192.168.50.1`, DNS `192.168.99.20`. | `[ ]` |
| 3.3 | Wi-Fi truy cập Internet qua NAT/PAT | `WLAN-LAPTOP-1` | `ping 8.8.8.10` và mở trình duyệt vào `8.8.8.10` | **Thành công** (0% packet loss), ra Internet bình thường. | `[ ]` |
| 3.4 | ACL cô lập Wi-Fi khỏi mạng nội bộ & Server | `WLAN-LAPTOP-1` (`192.168.50.x`) | `ping 192.168.10.50` (`TECH`) và `ping 192.168.99.10` (`INTERNAL-SRV`) | **Bị chặn** (`Destination host unreachable`) bởi `ACL-WIFI-POLICY` trên `SVI Vlan 50`. | `[ ]` |

## 4. Kiểm thử Bảo mật Layer 2 (DHCP Snooping & DAI)

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 4.1 | Trạng thái DHCP Snooping & Trust port | `SW-ACC-*` | `show ip dhcp snooping` | DHCP Snooping bật trên VLAN `10, 20, 30, 40, 50, 99`; `Gi0/1–2` là `Trusted`, các cổng `Fa` người dùng/AP là `Untrusted`. | `[ ]` |
| 4.2 | Bảng DHCP Snooping Binding | `SW-ACC-TECH`, `SW-ACC-HR` | `show ip dhcp snooping binding` | Ghi nhận đúng cặp `MAC - IP - VLAN - Interface` (gồm cả thiết bị Wi-Fi `VLAN 50` qua `Fa0/24`). | `[ ]` |
| 4.3 | Chặn giả mạo DHCP (Rogue DHCP) | Cắm thử một Server/Router cấp DHCP trái phép vào cổng `Fa0/10` | Kiểm tra PC xin IP và log trên Switch | Gói `DHCPOFFER` từ cổng `Untrusted` bị chặn hoàn toàn, client không nhận IP giả. | `[ ]` |
| 4.4 | Dynamic ARP Inspection (DAI) | `SW-ACC-*` | `show ip arp inspection` | DAI kích hoạt trên các VLAN truy cập (gồm `VLAN 50`); gói ARP hợp lệ đi qua bình thường, gói ARP giả mạo IP/MAC bị drop. | `[ ]` |

## 5. Kiểm thử Extended ACL (Chặn HR & SALE truy cập SERVERS)

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5.1 | `TECH` & `FIN` truy cập `SERVERS` | `PC-TECH` (`192.168.10.x`), `PC-FIN` (`192.168.30.x`) | `ping 192.168.99.10` (`INTERNAL-SRV`) | **Thành công** (Reply bình thường). | `[ ]` |
| 5.2 | Chặn `HR` truy cập `SERVERS` | `PC-HR` (`192.168.20.x`) | `ping 192.168.99.10` | **Bị chặn** (`Destination host unreachable`). | `[ ]` |
| 5.3 | Chặn `SALE` truy cập `SERVERS` | `PC-SALE` (`192.168.40.x`) | `ping 192.168.99.10` | **Bị chặn** (`Destination host unreachable`). | `[ ]` |
| 5.4 | `HR` & `SALE` vẫn giao tiếp VLAN khác & ra Internet | `PC-HR`, `PC-SALE` | `ping 192.168.10.x` và `ping 8.8.8.10` | **Thành công** (ACL chỉ chặn đích `192.168.99.0/24`). | `[ ]` |
| 5.5 | Bộ đếm khớp luật ACL trên SVI | `SW-DIST1`, `SW-DIST2` | `show access-lists` | Số gói `matches` tăng lên ở các dòng `deny` trên `ACL-BLOCK-HR-SERVERS`, `ACL-BLOCK-SALE-SERVERS` và `ACL-WIFI-POLICY`. | `[ ]` |

## 6. Kiểm thử NAT Overload (PAT), Internet & Luồng SSTP VPN

| STT | Hạng mục kiểm thử | Thiết bị thực hiện | Lệnh / Thao tác kiểm tra | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 6.1 | Truy cập dịch vụ ngoài Internet (PAT) | `PC-TECH`, `PC-SALE`, `WLAN-LAPTOP-1` | `ping 8.8.8.10` và truy cập Web Browser tới `8.8.8.10` | Truy cập trang web thành công. | `[ ]` |
| 6.2 | Bảng dịch địa chỉ NAT / Port Forward | `R-EDGE` | `show ip nat translations` | Hiển thị các phiên PAT ra `203.0.113.2` (gồm nguồn `192.168.50.x`) và dòng static TCP `203.0.113.2:443` $\leftrightarrow$ `192.168.99.25:443`. | `[ ]` |
| 6.3 | Thông mạch từ ngoài Internet tới WAN IP | `REMOTE-CLIENT` (`8.8.8.100`) | `ping 203.0.113.2` | **Thành công** (sẵn sàng cho đường hầm SSTP TCP 443). | `[ ]` |

## 7. Nhật ký kiểm thử (Logs)

*(Dán kết quả output thực tế từ Packet Tracer sau khi chạy kiểm thử vào bên dưới)*

```
! Ví dụ output show access-lists trên SW-DIST1:
! Extended IP access list ACL-WIFI-POLICY
!     10 permit udp 192.168.50.0 0.0.0.255 host 192.168.99.20 eq domain (6 matches)
!     20 permit tcp 192.168.50.0 0.0.0.255 host 192.168.99.20 eq domain
!     30 deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255 (8 matches)
!     40 deny ip 192.168.50.0 0.0.0.255 172.16.50.0 0.0.0.255
!     50 permit ip any any (14 matches)
```