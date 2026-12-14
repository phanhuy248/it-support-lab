## Ngày 4: Mạng cơ bản
- Đã làm: nối DC01 và PC01 vào mạng nội bộ LAB, đặt IP tĩnh, ping được hai chiều.
- Lỗi gặp: không thấy mục Internal Network trong Settings.
- Cách sửa: chuyển cửa sổ Settings sang chế độ Expert.
![Ping từ DC01](images/ngay-04-ping-dc01.png)
![Ping từ DC01](images/ngay-04-ping-pc01.png)

## Ngày 5: Active Directory và DNS
- Đã làm: cài AD DS và DNS trên DC01, tạo domain lab.internal, trỏ DNS của PC01 về 192.168.10.10, nslookup ra đúng IP.
- Lỗi gặp: sau khi khởi động lại, Server Manager không hiện AD DS và DNS.
- Cách xử lý: chạy Get-WindowsFeature AD-Domain-Services, DNS để xác nhận đã cài, rồi tải lại Server Manager.
![DNS](images/ngay-05-dns.png)

## Ngày 6: DHCP
- Đã làm: cài DHCP trên DC01, tạo scope 192.168.10.100 đến 192.168.10.200, chuyển PC01 sang nhận IP tự động.
- Thử lỗi: dừng dịch vụ DHCP, PC01 báo "unable to contact your DHCP server" và nhận IP 169.254.138.132.
- Cách xử lý: khởi động lại dịch vụ DHCP trên DC01, chạy ipconfig /renew trên PC01.
![DHCP](images/ngay-06-dhcp.png)

## Ngày 7: Vào domain và quản lý tài khoản
- Đã làm: đưa PC01 vào domain lab.internal, tạo OU IT, KeToan, NhanSu cùng người dùng và nhóm, đăng nhập PC01 bằng LAB\kt01.
- Xử lý yêu cầu: đặt lại mật khẩu, khóa, mở lại và chuyển phòng cho tài khoản.
- Lỗi gặp và cách sửa: chưa biết tạo OU ở đâu, mở dsa.msc trên DC01 rồi chuột phải lab.internal để tạo.
![Vào domain](images/ngay-07-domain.png)

## Ngày 8: Thư mục dùng chung và phân quyền
- Đã làm: tạo và chia sẻ thư mục KeToan, NhanSu trên DC01, bỏ quyền của nhóm Users, cấp quyền Modify cho GG_KeToan và GG_NhanSu.
- Thử nghiệm: thêm ns01 vào GG_KeToan thì sau khi đăng nhập lại ns01 mở được thư mục Kế toán, thử xong gỡ ra.
- Rút ra: quyền cấp theo nhóm, đổi nhóm phải đăng nhập lại mới có hiệu lực; quyền cuối cùng là quyền chặt hơn giữa Share và NTFS.
![Bị chặn khỏi thư mục Kế toán](images/ngay-08-phan-quyen.png)

## Ngày 9: Group Policy
- Đã làm: đặt chính sách mật khẩu và khóa tài khoản sau 5 lần sai; tạo KeToan-Policy tự gắn ổ K: và chặn Control Panel cho phòng Kế toán; mở khóa tài khoản kt01.
- Lỗi gặp: nhập sai mật khẩu nhiều lần, màn hình quay và báo "Invalid credentials, delaying next attempt".
- Cách xử lý: chờ Windows hết thời gian trì hoãn rồi đăng nhập lại, mở khóa tài khoản trong dsa.msc.

![Ổ mạng K](images/ngay-09-o-mang-k.png)
![Chặn Control Panel](images/ngay-09-chan-control-panel.png)
![Kết quả gpresult](images/ngay-09-gpresult.png)