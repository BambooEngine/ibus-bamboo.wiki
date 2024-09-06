1. Cài đặt các gói phụ thuộc
- make
- golang
- libgtk-3-dev
- libx11-dev
- libxtst-dev

```bash
# Debian/Ubuntu:
sudo apt-get install make golang libx11-dev libxtst-dev libgtk-3-dev

# Fedora
sudo dnf install make go libX11-devel libXtst-devel gtk3-devel

# CentOS, RHEL, ...
sudo yum install make go libX11-devel libXtst-devel gtk3-devel

# openSUSE Tumbleweed
sudo zypper install make go libX11-devel libXtst-devel gtk3-devel

# FreeBSD
sudo pkg install gmake go gcc pkgconf libX11 libXtst gtk3 bash
```
2. Download
```bash
wget https://github.com/BambooEngine/ibus-bamboo/archive/master.zip -O ibus-bamboo.zip
unzip ibus-bamboo.zip

# hoặc clone từ github:
git clone https://github.com/BambooEngine/ibus-bamboo.git
```
3. Build & install
```bash
cd ibus-bamboo
sudo make install

# Restart ibus
ibus restart
```

*Lưu ý:* để build dành FreeBSD. Hãy xóa các comment ở mục FreeBSD trong Makefile

Sau đó build & install
```bash
cd ibus-bamboo
sudo gmake PREFIX=/usr install

# Restart ibus
ibus restart
```

Nếu bạn sử dụng FreeBSD hãy sử câu lênh sau
```bash
cd ibus-bamboo
sudo gmake PREFIX=/usr/local install

# Restart ibus
ibus restart
```

Gỡ cài đặt
======
```bash
sudo make uninstall
ibus restart
```