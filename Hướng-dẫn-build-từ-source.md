1. Cài đặt các gói phụ thuộc
- make 
- golang
- ibus

Với Debian/Ubuntu:
```bash
sudo apt install ibus make golang
```
Với Fedora, CentOS, ...
```bash
sudo yum install ibus make go
```
2. Download mã nguồn
```bash
https://github.com/BambooEngine/ibus-bamboo/archive/master.zip
```
hoặc clone từ github:
```bash
git clone https://github.com/BambooEngine/ibus-bamboo.git
```
3. Build và install
```bash
 sudo make install
```
4. Restart ibus
```bash
ibus restart
```
Gỡ cài đặt:
```bash
sudo make uninstall
ibus restart
```