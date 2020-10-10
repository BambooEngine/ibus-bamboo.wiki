1. Cài đặt các gói phụ thuộc
- make 
- golang
- libx11-dev
- libxtst-dev

```bash
# Debian/Ubuntu:
sudo apt install make golang libx11-dev libxtst-dev

# Fedora, CentOS,...
sudo yum install make go libX11-devel libXtst-devel

# openSUSE Tumbleweed
sudo zypper install make go libX11-devel libXtst-devel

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

Gỡ cài đặt:
======
```bash
sudo make uninstall
ibus restart
```