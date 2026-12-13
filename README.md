## Ngày 4: Mạng cơ bản
- Đã làm: nối DC01 và PC01 vào mạng nội bộ LAB, đặt IP tĩnh, ping được hai chiều.
- Lỗi gặp: không thấy mục Internal Network trong Settings.
- Cách sửa: chuyển cửa sổ Settings sang chế độ Expert.
## Ngày 5: Active Directory và DNS
- Đã làm: cài AD DS và DNS trên DC01, tạo domain lab.internal, trỏ DNS của PC01 về 192.168.10.10, nslookup ra đúng IP.
- Lỗi gặp: sau khi khởi động lại, Server Manager không hiện AD DS và DNS.
- Cách xử lý: chạy Get-WindowsFeature AD-Domain-Services, DNS để xác nhận đã cài, rồi tải lại Server Manager.
