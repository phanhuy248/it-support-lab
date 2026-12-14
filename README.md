## Ngày 4: Mạng cơ bản
- Đã làm: nối DC01 và PC01 vào mạng nội bộ LAB, đặt IP tĩnh, ping được hai chiều.
- Lỗi gặp: không thấy mục Internal Network trong Settings.
- Cách sửa: chuyển cửa sổ Settings sang chế độ Expert.
## Ngày 5: Active Directory và DNS
- Đã làm: cài AD DS và DNS trên DC01, tạo domain lab.internal, trỏ DNS của PC01 về 192.168.10.10, nslookup ra đúng IP.
- Lỗi gặp: sau khi khởi động lại, Server Manager không hiện AD DS và DNS.
- Cách xử lý: chạy Get-WindowsFeature AD-Domain-Services, DNS để xác nhận đã cài, rồi tải lại Server Manager.
## Ngày 6: DHCP
- Đã làm: cài DHCP trên DC01, tạo scope 192.168.10.100 đến 192.168.10.200, chuyển PC01 sang nhận IP tự động.
- Thử lỗi: dừng dịch vụ DHCP, PC01 báo "unable to contact your DHCP server" và nhận IP 169.254.138.132.
- Cách xử lý: khởi động lại dịch vụ DHCP trên DC01, chạy ipconfig /renew trên PC01.
## Ngày 7: Vào domain và quản lý tài khoản
- Đã làm: đưa PC01 vào domain lab.internal, tạo OU IT, KeToan, NhanSu cùng người dùng và nhóm, đăng nhập PC01 bằng LAB\kt01.
- Xử lý yêu cầu: đặt lại mật khẩu, khóa, mở lại và chuyển phòng cho tài khoản.
- Lỗi gặp và cách sửa: chưa biết tạo OU ở đâu, mở dsa.msc trên DC01 rồi chuột phải lab.internal để tạo.
