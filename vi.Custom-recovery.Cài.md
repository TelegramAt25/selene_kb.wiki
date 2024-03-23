Hướng dẫn cài recovery

RVendor với SVendor chung cách cài, nhưng phải dùng bản recovery khác nhau, để ý kĩ trước khi cài

### platform-tools

#### Chuẩn bị

- PC / laptop / gì chạy được là được

    - Windows 7 hoặc mới hơn
    - Linux distro nào mới mới là đưọc (?)
    - MacOS idk

- Máy đã unlock bootloader

- Thẻ nhớ hoặc USB OTG (không cần "cũng được, nhưng sẽ phức tạp hơn)

- Một cọng dây sạc ổn

#### Các bước

1. Lấy vài thứ cần thiết

    - Bản recovery bạn muốn cài
        - Có thể tìm trong [Tổng hợp](vi.Custom-recovery.Tổng-hợp)

    - Boot image của ROM bạn đang dùng
        - Với MIUI, bạn có thể tìm trong [kênh Telegram selene_bootimg](https://t.me/selene_bootimg)

    - Một vbmeta image
        - Có thể tìm trong ROM fastboot, hoặc dùng [cái này](https://t.me/unofficial_selene_group_i_guess/2559)

    Copy bản recovery với boot image ra thẻ nhớ hoặc USB OTG 

2. [Cài platform-tools](en.Tools.platform_tools#installation)

3. Đưa máy về chế độ fastboot

    Có thể dùng một trong hai cách này

    - Dùng phím cứng
        1. Tắt nguồn máy
        2. Ấn giữ nút nguồn và tăng âm lượng
        3. Khi thấy logo FASTBOOT thì thả

    - Dùng ADB
        1. Bật ADB trên điện thoại lên
        2. Mở command prompt / terminal, gõ  `adb reboot bootloader`  rồi nhấn Enter
        3. Đợi nó lên logo FASTBOOT

4. Trên máy tính, mở command prompt / terminal, chạy các lệnh sau

```bash
# những cái đằng sau dấu # là ghi chú, bạn không cần gõ
# thay *.img bằng tên tệp / đường dẫn của bạn
# cũng có thể kéo thả tệp img vào cửa sổ, để nó tự điền đủ

# tắt verified boot
fastboot flash --disable-verification --disable-verity flash vbmeta vbmeta.img

# flash recovery
fastboot flash boot recovery.img

# khởi động vào recovery
# bạn vừa thay boot của rom bằng recovery nên nó tạm chưa về android được, đi tiếp
fastboot reboot
```

5. Trên điện thoại, giờ đang ở recovery, theo các bưóc sau

    - trên TWRP

        Install - Install image - boot image bạn đã copy ở bước 1 - chọn Boot - Kéo thanh Swipe to flash

        back

        Install - recovery bạn đã copy ở bưóc 1 - chọn Install recovery ramdisk - Kéo thanh Swipe to flash
        
        back
    
    Các bản fork của TWRP (OrangeFox, PBRP, SHRP) cũng làm tương tự

6. Dùng

    Sau bưóc 5, có thể test bằng cách khởi động lại vào recovery một lần (để xem nó có "bay" không) rồi khởi động về system

    Nếu bạn về được Android thì chúc mừng, bạn đã cài thành công

### Tapin Recovery Installer

    to be added
