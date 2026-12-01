# CƠ SỞ LÝ THUYẾT HỆ THỐNG MẠNG DOANH NGHIỆP

## 1. Kiến trúc mạng & Phân lớp (3-Tier + Edge/WAN)
Mô hình phân lớp **3-Tier (Access – Distribution – Core)** kết hợp **Edge/WAN** chia hệ thống mạng thành các tầng chức năng độc lập nhằm tối ưu khả năng mở rộng, cô lập sự cố và đảm bảo tính sẵn sàng cao:

* **Access Layer:** Tầng biên kết nối trực tiếp các thiết bị đầu cuối (PC, máy trạm, máy chủ) vào mạng. Đảm nhận phân tách miền quảng bá (broadcast domain) theo VLAN, thực thi chính sách bảo mật cổng truy cập và kết nối lên tầng Distribution.
* **Distribution Layer:** Tầng trung gian tổng hợp lưu lượng từ các Access Switch, thực hiện định tuyến liên VLAN (Inter-VLAN Routing), đóng vai trò Default Gateway nội bộ, chuyển tiếp DHCP Relay, áp đặt chính sách lọc lưu lượng (ACL) và kết nối lên tầng Core.
* **Core Layer:** Tầng xương sống (backbone) chịu trách nhiệm chuyển mạch/định tuyến tốc độ cao và độ trễ thấp giữa các khối Distribution và đẩy lưu lượng lên tầng biên. Tránh cấu hình chính sách lọc nặng để không làm giảm thông lượng.
* **Edge & WAN / Internet:** Tầng biên kết nối mạng nội bộ với nhà cung cấp dịch vụ (ISP) và Internet. Đảm nhận định tuyến ra mạng ngoài, dịch địa chỉ mạng (NAT/PAT), chuyển tiếp cổng dịch vụ từ xa và kết nối tới các tài nguyên/dịch vụ ngoài mạng nội bộ.

---

## 2. Phân tách VLAN, Trunking & Spanning Tree Protocol (STP)

### Phân tách VLAN & Trunking
* **VLAN (Virtual Local Area Network – IEEE 802.1Q):** Chia một mạng vật lý thành nhiều mạng logic độc lập, mỗi VLAN là một broadcast domain và thường tương ứng với một subnet riêng. Giúp giảm lưu lượng broadcast không cần thiết, tăng tính tổ chức và bảo mật theo phòng ban/chức năng (`TECH`, `HR`, `FIN`, `SALE`, `SERVERS`).
* **Access Port & Trunk Port:**
  * *Access Port:* Chỉ thuộc về một VLAN duy nhất, mang khung dữ liệu không gắn thẻ (untagged) tới thiết bị đầu cuối.
  * *Trunk Port (802.1Q):* Cho phép lưu lượng của nhiều VLAN đi qua trên cùng một liên kết vật lý bằng cách chèn tag VLAN (802.1Q) vào frame Ethernet, giúp tiết kiệm cổng và đường truyền giữa các switch.

### Spanning Tree Protocol (STP)
* Khi mạng chuyển mạch có các đường liên kết dự phòng (như Access nối song song lên cả `SW-DIST1` và `SW-DIST2`), các vòng lặp Layer 2 (L2 loop) có thể phát sinh nếu không có cơ chế kiểm soát.
* **Tác hại của L2 loop:** Gây bão quảng bá (broadcast storm), làm tràn/không ổn định bảng địa chỉ MAC (MAC address table instability) và nhân bản khung dữ liệu (duplicate frames).
* **Cơ chế của STP (IEEE 802.1D / RSTP 802.1w / Rapid-PVST+):** Xây dựng cây khung bao không chu trình bằng cách trao đổi các gói tin **BPDU (Bridge Protocol Data Units)**, bầu chọn **Root Bridge**, xác định **Root Port**, **Designated Port** và đưa các cổng dư thừa sang trạng thái chặn chuyển tiếp (**Blocking / Discarding**) để ngăn vòng lặp. Khi đường chính gặp sự cố, giao thức tính toán lại và mở cổng dự phòng để duy trì kết nối.

---

## 3. Định tuyến liên VLAN & Định tuyến động OSPF

### Định tuyến liên VLAN (Inter-VLAN Routing)
* Các VLAN khác nhau là các subnet IP khác nhau nên không thể giao tiếp trực tiếp ở Layer 2.
* Trên Switch Layer 3 (tầng Distribution), bật chức năng định tuyến (`ip routing`) và cấu hình các giao diện ảo **SVI (Switch Virtual Interface)** tương ứng từng VLAN để đóng vai trò Default Gateway, định tuyến gói tin giữa các VLAN nội bộ.

### Định tuyến động OSPF (Open Shortest Path First)
* OSPF là giao thức định tuyến nội bộ (IGP) theo thuật toán **Link-State**, sử dụng thuật toán **Dijkstra (SPF)** để tính đường đi ngắn nhất dựa trên **Cost** (mặc định tính theo băng thông giao diện: $\text{Cost} = \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}}$).
* Các router/switch L3 trao đổi bản tin **Hello** để duy trì quan hệ láng giềng (Neighbor/Adjacency) và trao đổi **LSA (Link-State Advertisement)** để đồng bộ cơ sở dữ liệu liên kết (LSDB) trong cùng một vùng (Area 0).
* Ưu điểm: hội tụ nhanh, hỗ trợ VLSM/CIDR tốt, tránh vòng lặp định tuyến hiệu quả và dễ mở rộng theo cấu trúc phân cấp (Area).
* **Default Route (`0.0.0.0/0`):** Cấu hình tại Edge Router trỏ về ISP Router để chuyển tiếp mọi lưu lượng ra ngoài mạng nội bộ.

---

## 4. Cấp IP tự động DHCP & Relay (Kèm mô phỏng Standby)

### Giao thức DHCP (Dynamic Host Configuration Protocol)
* Tự động cấp phát cấu hình mạng cho client (IP Address, Subnet Mask, Default Gateway, DNS Server) theo quy trình **DORA** (**Discover – Offer – Request – Acknowledge**), giúp giảm cấu hình thủ công và hạn chế nhầm lẫn IP.
* **Mô phỏng Active – Standby:** Dùng 2 DHCP Server tại vùng máy chủ (`VLAN 99`) để tăng tính sẵn sàng. Trong mô phỏng đơn giản (không có cơ chế đồng bộ lease tự động giữa hai server), có thể chia dải IP tách biệt giữa hai pool hoặc bật dịch vụ trên server dự phòng khi server chính gặp sự cố để tránh cấp trùng IP.

### DHCP Relay (`ip helper-address`)
* Gói tin `DHCP Discover` ban đầu là **broadcast** (`255.255.255.255`), mà router/SVI mặc định không chuyển tiếp broadcast qua các subnet/VLAN khác nhau.
* Khi DHCP Server nằm ở subnet khác (`VLAN 99`) so với các VLAN client (`10, 20, 30, 40`), giao diện Gateway (SVI) cấu hình **`ip helper-address`** sẽ bắt gói DHCP broadcast và chuyển tiếp dưới dạng **unicast** tới địa chỉ DHCP Server.

---

## 5. Bảo mật Layer 2 & Kiểm soát truy cập (DHCP Snooping, DAI & Extended ACL)

### DHCP Snooping (Chống giả mạo máy chủ DHCP)
* **Nguy cơ tấn công:** Kẻ tấn công cắm một Rogue DHCP Server vào cổng người dùng để cấp IP sai, giả mạo Default Gateway hoặc DNS Server nhằm nghe lén/chuyển hướng lưu lượng.
* **Cơ chế hoạt động:**
  * Phân loại các cổng trên Switch thành **Trusted** (các cổng uplink Trunk nối lên Distribution và cổng nối tới DHCP Server hợp lệ) và **Untrusted** (tất cả cổng Access nối tới người dùng đầu cuối).
  * Switch chặn các bản tin phản hồi từ server (`DHCPOFFER`, `DHCPACK`, `DHCPNAK`) đi vào từ cổng **Untrusted**.
  * Đồng thời, DHCP Snooping ghi nhận các thông tin hợp lệ gồm **MAC Address, IP Address, Lease Time, VLAN, Interface** vào **DHCP Snooping Binding Table** làm cơ sở dữ liệu tin cậy cho các tính năng bảo mật kế tiếp.

### Dynamic ARP Inspection – DAI (Chống tấn công giả mạo ARP)
* **Nguy cơ tấn công (ARP Spoofing / Poisoning):** Giao thức ARP không có cơ chế xác thực, cho phép thiết bị độc hại gửi gói ARP Reply giả mạo để chiếm quyền nhận lưu lượng của Default Gateway hoặc máy trạm khác (tấn công Man-in-the-Middle).
* **Cơ chế hoạt động:**
  * DAI chặn và kiểm tra mọi gói tin **ARP Request / ARP Reply** nhận được trên các cổng **Untrusted**.
  * Switch đối chiếu cặp địa chỉ **Source MAC – Source IP** bên trong gói tin ARP với bảng **DHCP Snooping Binding Table** (hoặc ARP ACL đối với thiết bị đặt IP tĩnh). Nếu không trùng khớp, gói tin ARP bị hủy bỏ ngay lập tức và có thể giới hạn tốc độ gói ARP (`ip arp inspection limit rate`) để chống ngập lụt.

### Extended Access Control List (ACL) phân quyền truy cập nội bộ
* **Mục đích:** Mặc định khi bật định tuyến liên VLAN (Inter-VLAN Routing), mọi VLAN đều có thể giao tiếp với nhau. Trong môi trường doanh nghiệp, cần giới hạn quyền truy cập theo nguyên tắc đặc quyền tối thiểu (Least Privilege) để bảo vệ vùng máy chủ trung tâm (`VLAN 99`).
* **Chính sách áp dụng cho `HR` (`VLAN 20`) và `SALE` (`VLAN 40`):**
  * Ngăn chặn lưu lượng từ `192.168.20.0/24` (**HR**) và `192.168.40.0/24` (**SALE**) truy cập trực tiếp vào dải mạng máy chủ `192.168.99.0/24` (**SERVERS**).
  * Áp dụng Extended ACL theo chiều **inbound (`in`)** trên các giao diện `SVI Vlan 20` và `SVI Vlan 40` tại tầng Distribution (`SW-DIST1`, `SW-DIST2`) để lọc gói tin ngay tại cửa ngõ trước khi định tuyến sang VLAN khác.
  * **Lưu ý kỹ thuật với DHCP Relay:** Gói tin `DHCP Discover` có IP nguồn `0.0.0.0` và IP đích broadcast `255.255.255.255` được xử lý bởi `ip helper-address` trước khi chuyển thành unicast tới DHCP Server (`192.168.99.11` / `.12`), do đó việc chặn nguồn `192.168.20.0/24` và `192.168.40.0/24` tới `192.168.99.0/24` không làm ảnh hưởng đến quá trình xin cấp IP động của máy trạm HR và SALE.

---

## 6. Mô hình Domain (Active Directory) trong LAN
* **Active Directory Domain Services (AD DS):** Dịch vụ quản lý danh tính và tài nguyên tập trung trong mạng nội bộ theo mô hình **Domain** (ví dụ `corp.local`), do **Domain Controller (DC)** đảm nhiệm.
* **Thành phần & chức năng chính:**
  * Quản lý tập trung **User, Group, Computer** và phân cấp theo **OU (Organizational Units)**.
  * Xác thực và phân quyền truy cập thống nhất trên toàn hệ thống (dựa trên các giao thức như Kerberos/NTLM).
  * Áp dụng **Group Policy (GPO)** để chuẩn hóa cấu hình và chính sách bảo mật cho máy trạm/máy chủ tham gia domain.
* **DNS nội bộ (Internal DNS):** Tích hợp chặt chẽ với AD để phân giải tên miền nội bộ (giúp client định vị DC và dịch vụ trong domain), đồng thời cấu hình **Forwarders** để chuyển tiếp các truy vấn tên miền bên ngoài ra máy chủ DNS ngoài mạng.

---

## 7. Remote Access VPN qua Internet với SSTP
* **VPN (Virtual Private Network):** Tạo đường hầm truyền dữ liệu an toàn đi qua hạ tầng mạng công cộng (Internet), giúp người dùng từ xa truy cập tài nguyên mạng nội bộ như đang làm việc tại văn phòng.
* **SSTP (Secure Socket Tunneling Protocol):** Giao thức VPN từ xa của Microsoft đóng gói lưu lượng **PPP (Point-to-Point Protocol)** bên trong kênh **TLS/SSL trên cổng TCP 443**.
* **Đặc điểm & cơ chế hoạt động:**
  * **Khả năng xuyên qua NAT/Firewall:** Sử dụng cổng **TCP 443** (tương tự HTTPS), giúp kết nối ít bị chặn ở các mạng trung gian so với nhiều giao thức VPN truyền thống.
  * **Bảo mật bằng TLS & chứng chỉ:** Kênh truyền được mã hóa qua SSL/TLS; client xác thực server thông qua **chứng chỉ số (Certificate)** và xác thực người dùng (ví dụ MS-CHAP v2 / EAP) đối chiếu với **AD**.
  * **Luồng dữ liệu & định tuyến hai chiều:** Gói tin từ Remote Client đi qua Internet tới Edge Router (được chuyển tiếp TCP 443 vào VPN Server), sau khi xác thực thành công sẽ được cấp IP thuộc dải VPN riêng và định tuyến vào LAN. Các thiết bị định tuyến nội bộ cần có đường đi phản hồi (route về dải IP VPN) để đảm bảo giao tiếp hai chiều thông suốt.

---

## 8. Dịch địa chỉ NAT Overload (PAT) & Dịch vụ mạng
* **NAT (Network Address Translation):** Dịch địa chỉ IP (thường giữa địa chỉ riêng RFC 1918 trong LAN và địa chỉ công cộng/WAN bên ngoài) để các thiết bị mạng nội bộ giao tiếp ra mạng ngoài.
* **NAT Overload / PAT (Port Address Translation):** Cho phép nhiều máy trạm/máy chủ trong LAN dùng chung **một địa chỉ IP WAN** bằng cách phân biệt các phiên kết nối thông qua **số cổng nguồn (Source Port)** trong bảng dịch NAT.
* **Dịch vụ kiểm thử (Internal Server, DNS Server, Web Server):** Phục vụ kiểm chứng khả năng truy cập tài nguyên nội bộ, phân giải tên miền và truy cập dịch vụ web qua mạng/Internet.