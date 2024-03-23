Một khái niệm khá xa lạ với người mới...?

# R vendor

### định nghĩa

MIUI 12.5 vendor (R có nghĩa là Android 11)

### trạng thái

phần lớn ROM AOSP đều dùng vendor này

- cũ, "ổn định"
- kernel mã nguồn mở

    (bây giờ) chi có vendor này có custom kernel

- dev tương đối "sống"

### vấn đề chung

#### trên custom ROM AOSP

- bay sạc nhanh

    - cách vá: chơi TherMods hoặc các module thermal killer khác (không khuyến khích)

- (A12 và cũ hơn) có thể không bật được trên một số máy
    
    beo gồm: special case (cộng đồng Indonesia hay gọi là "sc"), máy màn FTS 

    - giải pháp: flash custom kernel bất kì, trừ Yukina-Starlight

- (A14) bay USB DAC, có phần mềm ngoài cứu được (?)
- (eos) bay NFC

# S vendor

### định nghĩa

MIUI 13 / 14 vendor (S có nghĩa là Android 12, nhưng Xiaomi vẫn để MIUI 14 tương đối giống)

### trạng thái

recovery cho vendor này chạy trên cả MIUI 13 và 14

custom ROM AOSP trên con này khá hiếm và ít dùng, do một số sự bất ổn định _chưa_ được giải quyết
