1. Cài đặt các gói phụ thuộc
- make 
- golang
- libx11-dev
- libxt-dev

```bash
# Debian/Ubuntu:
sudo apt install make golang libx11-dev libxt-dev

# Fedora, CentOS,...
sudo yum install make go libX11-devel libxt-devel
```
2. Download
```bash
wget https://github.com/BambooEngine/ibus-bamboo/archive/master.zip -O ibus-bamboo.zip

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