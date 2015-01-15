1. Upload file BuildRaid1.sh lên server
2. Gõ lệnh:  
`vgdisplay`   
(Nếu không ra gì hết =>lúc cài Xen đã bị lỗi => format hết ổ cứng và cài lại.   
Đề nghị : dùng Gpart ở cd hirenboot 15 để format sạch sẽ.)
3. Copy VG Name
4. Gõ lệnh :  
`chmod +x BuildRaid1.sh`  
`./BuildRaid1.sh`   
5. Khi hiện ra dòng chữ "Nhap vao VG name :" : paste VG name đã copy từ trước vào, enter.
6. Sau khi server khởi động lại, gõ lệnh :   
`mdadm -a /dev/md0 /dev/sda1`   
`mdadm -a /dev/md1 /dev/sda2`   
`mdadm -a /dev/md2 /dev/sda3`   
`watch -n 1 cat /proc/mdstat` (lệnh này để theo dõi tiến trình sync dữ liệu giữa 2 ổ cứng)

Lỗi & cách khắc phục :

1. Nếu khi gõ vgdisplay không thấy hiện ra giống như hình bên trên:
- Cần phải format lại ổ cứng và gài lại XenServer.
(Nên dùng Gpart trên hiren boot 15.2 để format sạch sẽ)

2. Nếu khi gõ lệnh mdadm -a /dev/md0 /dev/sda1 thấy lỗi : mdadm device or resource busy
- Thực hiện theo các bước sau :   
•Tắt server   
•Vô BIOS chuyển boot mặc định về ổ thứ 2   
•Mở server   
•Thử lại lệnh : mdadm -a /dev/md0 /dev/sda1