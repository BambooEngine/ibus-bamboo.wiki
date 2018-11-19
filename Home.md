IBus Bamboo - Bộ gõ tiếng Việt cho Linux
===================================

### Sơ lược tính năng
* Hỗ trợ tất cả các bảng mã phổ biến:
  * Unicode, TCVN (ABC)
  * VIQR, VNI, VPS, VISCII, BK HCM1, BK HCM2,…
  * Unicode UTF-8, Unicode NCR - for Web editors.
* Nhiều kiểu gõ:
  * Simple Telex, Telex 2, Telex 3, Telex + VNI + VIQR
  * VNI, VIQR, Microsoft layout
* Nhiều chế độ gõ:
  * Kiểm tra chính tả (tự động khôi phục tiếng anh với từ gõ sai)
  * Dấu thanh chuẩn và dấu thanh kiểu mới
  * Bỏ dấu tự do

Cài đặt và cấu hình
------------------

### Cài đặt (Ubuntu)

```sh
sudo add-apt-repository ppa:bamboo-engine/ibus-bamboo
sudo apt-get update
sudo apt-get install ibus-bamboo
ibus restart
```

*Hướng dẫn cài đặt từ mã nguồn: [wiki](https://github.com/BambooEngine/ibus-bamboo/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-build-t%E1%BB%AB-source)*

### Gỡ bỏ
```
sudo apt remove ibus-bamboo
ibus restart
```

Góp ý và báo lỗi
--------------
https://github.com/BambooEngine/ibus-bamboo/issues
