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

### Gỡ bỏ
```
sudo apt remove ibus-bamboo
ibus restart
```
Các vấn đề thường gặp
--------------
  * [Gõ "ư" bằng cách gõ "w" hoặc "\]"](https://github.com/BambooEngine/ibus-bamboo/wiki/Gõ-"ư"-bằng-cách-gõ-"w"-hoặc-"%5D")
  * [Gặp vấn đề với "Tự định nghĩa kiểu gõ"?](https://github.com/BambooEngine/ibus-bamboo/issues/86)
  * [Tôi muốn sửa dấu của từ bất kì trong văn bản giống như LabanKey?](https://github.com/BambooEngine/ibus-bamboo/wiki/T%C3%B4i-mu%E1%BB%91n-s%E1%BB%ADa-d%E1%BA%A5u-c%E1%BB%A7a-t%E1%BB%AB-b%E1%BA%A5t-k%C3%AC-trong-v%C4%83n-b%E1%BA%A3n-gi%E1%BB%91ng-nh%C6%B0-LabanKey%3F)
  * [Không muốn hiện <u>gạch chân</u>/tooltip trong phần mềm abc xyz?](https://github.com/bambooengine/ibus-bamboo#h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng)
  * [Tại sao không gõ được tiếng Việt trong ứng dụng snap/flatpak?](Tại-sao-không-gõ-được-tiếng-Việt-trong-ứng-dụng-snap%3F)
  * [Không gõ được tiếng việt trong phần mềm abc xyz?](https://github.com/BambooEngine/ibus-bamboo/wiki/Kh%C3%B4ng-g%C3%B5-%C4%91%C6%B0%E1%BB%A3c-ti%E1%BA%BFng-vi%E1%BB%87t-tr%C3%AAn-ph%E1%BA%A7n-m%E1%BB%81m-%60abc-xyz%60)
  * [Ibus không tự khởi động cùng hệ điều hành?](https://github.com/BambooEngine/ibus-bamboo/issues/180)

Góp ý và báo lỗi
--------------
https://github.com/BambooEngine/ibus-bamboo/issues
