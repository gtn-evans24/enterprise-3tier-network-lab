# DANH SÁCH KIỂM THỬ & NHẬT KÝ ĐỐI CHIẾU (TEST CHECKLIST & LOGS)

## 1. Danh sách hạng mục kiểm thử

| STT | Hạng mục kiểm thử | Thiết bị / Nguồn test | Đích / Lệnh kiểm tra | Kỳ vọng kết quả | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | Trạng thái cổng & Trunk | `SW-ACC-*`, `SW-DIST1/2` | `show interfaces trunk` | Các cổng trunk lên `trunking`, cho phép VLAN `10,20,30,40,99` | `[ ]` |
| **02** | Trạng thái STP & Root Bridge | `SW-DIST1`, `SW-DIST2`, `SW-ACC-*` | `show spanning-tree vlan 10` | `SW-DIST1` là Root cho VLAN cấu hình; không có L2 loop, cổng dự phòng `BLK/ALT` | `[ ]` |
| **03** | Quan hệ láng giềng OSPF | `SW-DIST1/2`, `SW-CORE`, `R-EDGE` | `show ip ospf neighbor` | Trạng thái `FULL` giữa các láng giềng Area 0 | `[ ]` |
| **04** | Bảng định tuyến & Default Route | `SW-DIST1`, `SW-CORE`, `R-EDGE` | `show ip route` | Học đủ các mạng `/24`, `/30`, tuyến về `172.16.50.0/24` và `0.0.0.0/0` | `[ ]` |
| **05** | Cấp IP tự động qua DHCP Relay | `PC-TECH`, `PC-HR`, `PC-FIN`, `PC-SALE` | `ipconfig /all` (hoặc tab IP DHCP) | Nhận đúng IP theo VLAN, Gateway `.1`, DNS `192.168.99.20` | `[ ]` |
| **06** | Dự phòng DHCP Standby | `DHCP-SRV-1` (tắt dịch vụ) $\rightarrow$ `PC-TECH` | Renew DHCP trên `PC-TECH` | Vẫn nhận IP hợp lệ từ `DHCP-SRV-2` (`192.168.99.12`) | `[ ]` |
| **07** | Liên VLAN & Vùng Server (VLAN 99) | `PC-TECH` | `ping 192.168.99.20`, `ping 192.168.99.25` | Thông mạch liên VLAN tới `AD-DC` và `VPN-SSTP` | `[ ]` |
| **08** | PAT ra Internet (DNS / Web) | `PC-TECH` | `ping 8.8.8.10`, `show ip nat translations` | Đi ra ngoài qua `203.0.113.2`, bảng NAT hiển thị bản dịch `inside -> outside` | `[ ]` |
| **09** | Port Forwarding TCP 443 (SSTP) | `REMOTE-CLIENT` (`8.8.8.100`) | Kết nối tới `203.0.113.2:443` & `show ip nat translations` | Gói tin TCP 443 được chuyển tiếp tới `192.168.99.25:443` | `[ ]` |
| **10** | Dự phòng đường link / thiết bị | Ngắt 1 link lên `SW-DIST1` hoặc `SW-CORE` | `ping` liên tục từ PC ra Gateway/Server | Có rớt 1–2 gói lúc hội tụ rồi khôi phục kết nối | `[ ]` |

---

## 2. Mẫu ghi log kiểm thử thực tế (Điền kết quả khi chạy lab)

### Kiểm thử OSPF Neighbor (`SW-CORE`)
```text
SW-CORE#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:34    10.10.1.1       GigabitEthernet0/1
2.2.2.2           1   FULL/DR         00:00:36    10.10.2.1       GigabitEthernet0/2
4.4.4.4           1   FULL/DR         00:00:32    10.10.3.2       GigabitEthernet0/3
```

### Kiểm thử NAT / PAT Translations (`R-EDGE`)
```text
R-EDGE#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 203.0.113.2:12   192.168.10.50:12   8.8.8.10:12        8.8.8.10:12
tcp 203.0.113.2:443   192.168.99.25:443  ---                ---
```

---

## 3. Nhật ký lỗi thường gặp & cách xử lý (Troubleshooting Notes)

1. **PC không nhận được IP DHCP qua VLAN:**
   * *Nguyên nhân phổ biến:* Thiếu `ip helper-address` trên SVI của VLAN, quên `no shutdown` trên SVI, hoặc Trunk chưa cho phép `VLAN 99` đi qua.
   * *Cách khắc phục:* Kiểm tra `show ip interface brief` (SVI phải `up/up`), `show interfaces trunk` (có VLAN `10,20,30,40,99`), và kiểm tra cấu hình `ip helper-address` trỏ đúng IP DHCP Server.
2. **OSPF không lên trạng thái FULL:**
   * *Nguyên nhân phổ biến:* Sai wildcard mask trong câu lệnh `network`, lệch subnet `/30` hai đầu liên kết, hoặc cổng L3 quên `no switchport`.
   * *Cách khắc phục:* Đối chiếu `show ip ospf interface brief` và `show ip interface brief` trên cả hai đầu kết nối.
3. **Ping ra Internet (`8.8.8.10`) thất bại dù OSPF đã chạy:**
   * *Nguyên nhân phổ biến:* Thiếu `ip nat inside` / `ip nat outside`, quên `default-information originate` trên `R-EDGE`, hoặc dải IP nguồn chưa nằm trong ACL PAT.
   * *Cách khắc phục:* Kiểm tra `show ip route` trên `R-EDGE` có `S* 0.0.0.0/0`, kiểm tra `show access-lists ACL-NAT-LAN` và `show ip nat statistics`.