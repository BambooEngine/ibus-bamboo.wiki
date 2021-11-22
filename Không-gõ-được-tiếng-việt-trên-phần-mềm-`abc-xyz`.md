Bạn đã cài đặt `ibus-bamboo` nhưng có vẻ như không gõ tiếng Việt? Hãy thực hiện một số bước test dưới đây.

### Kiểm tra xem bạn đã khởi động ibus chưa
Để thực hiện việc này bạn chỉ cần chạy lệnh sau

```sh
ibus-setup
```

Nếu `ibus` chưa được khởi động thì sẽ có một bảng hiện ra hỏi rằng bạn muốn bật `ibus` không, hãy chọn `yes`. Sau khi `ibus` khởi động, chuyển sang engine `Vietnamese - Bamboo` để có thể gõ tiếng Việt. 

**Lưu ý:** Bạn cần tắt đi và khởi động lại chương trình đang chạy để `ibus` có hiệu lực

Nếu vấn đề vẫn chưa được xử lý, xem tiếp bước sau.

### Chuyển sang chế độ gõ khác
Điểm khác biệt giữa `ibus-bamboo` và các bộ gõ khác là `ibus-bamboo` cung cấp nhiều chế độ gõ khác nhau (tránh nhầm lẫn **chế độ gõ** với **kiểu gõ**, các kiểu gõ bao gồm `telex`, `vni`, ...). Một số phần mềm có thể hoạt động tốt ở chế độ gõ này nhưng không hoạt động trong chế độ gõ khác.


Để chuyển đổi giữa các chế độ gõ, chỉ cần nhấn vào một khung nhập liệu (một cái hộp để nhập văn bản) nào đó, sau đó nhấn tổ hợp <kbd>Shift</kbd>+<kbd>~</kbd>, một bảng với những chế độ gõ hiện có sẽ xuất hiện, bạn chỉ cần nhấn phím số tương ứng để lựa chọn.
![](https://user-images.githubusercontent.com/26364140/61837037-28e23780-aead-11e9-9012-7e5a3499b0ec.png)

### Kiểm tra biến môi trường
Hiểu một cách nôm na, trong linux có những biến môi trường mà sẽ quyết định các phần mềm sẽ hoạt động như thế nào. Một số biến môi trường sẽ quyến định rằng input method server nào sẽ được dùng. Để kiểm tra những biến môi trường đó các bạn chạy.

```sh
env | grep "IM_MODULE\|XMODIFIERS"
```

Kết quả trả về sẽ có **dạng** kiểu như:
```sh
GTK_IM_MODULE=ibus
QT_IM_MODULE=xim
XMODIFIERS=@im=xim
QT4_IM_MODULE=xim
CLUTTER_IM_MODULE=xim
```

Việc cài đặt biến môi trường là để đảm bảo các phần mềm khác sẽ sử dụng ibus. Để cài đặt các bạn thêm những dòng sau vào trong file `~/.xprofile`, `~/.profile`,  `~/.bashrc` và `~/.xsessionrc` (trong một số distro, ví dụ Debian, file này được dùng thay vì `.profile` và `.xprofile`):

```sh
export GTK_IM_MODULE=ibus
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
# Dành cho những phần mềm dựa trên qt4
export QT4_IM_MODULE=ibus
# Dành cho những phần mềm dùng thư viện đồ họa clutter/OpenGL
export CLUTTER_IM_MODULE=ibus
export GLFW_IM_MODULE=ibus
```
hoặc chạy lệnh sau
```
im-config -n ibus
```

Việc cài đặt trên chỉ có hiệu lực cho người dùng hiện tại, nếu muốn cài đặt cho toàn bộ hệ thống hãy để những dòng trên vào file `/etc/bash.bashrc` và `/etc/profile`. 

Sau khi thực hiện thay đổi, bạn cần thoát đăng nhập và vào lại để thay đổi có hiệu lực. Nếu bạn chạy phần mềm từ terminal thì thay đổi sẽ có hiệu lực ngay lập tức đối với các terminal mới mở.


**Lưu ý:** 
- Nếu bạn dùng shell khác như `zsh` thì thay vì `.bashrc`, hãy thêm vào `.zshrc`. Tương tự với `fish` hay những shell khác.
- Nếu setup như trên không được, bạn có thể thử chạy `ibus-daemon -rdx` (chạy ibus xim server).
- File `.profile` được thực thi khi bạn login vào hệ thống, còn file `.bashrc` được thực thi mỗi khi bạn mở terminal và chỉ có hiệu lực trong terminal đó.

### Làm hết các bước trên vẫn không gõ được tiếng Việt?

Nếu bạn vẫn chưa thể gõ trên một số ứng dụng, hãy thực hiện các bước dưới đây.

1. Đặt biến `XMODIFERS` như sau (nếu bạn mở 1 terminal mới hay chạy 1 shell mới sau khi chạy bước này thì phải chạy lại nhé)
```shell
export XMODIFERS=@im=ibus
```
2. Chạy lại `ibus-daemon` với tùy chọn sau:
```sh
ibus-daemon -rdx
```
3. Thay đổi thử các biến khác thành `ibus` hoặc `xim` xem ibus có hoạt động trên chương trình mà bạn dùng hay không, nhưng phải giữ nguyên biến `XMODIFERS`. Ví dụ, mình gặp vấn đề không gõ được trên `chromium` với `teams`. Do cả 2 ứng dụng trên dùng `chromium` và dùng GTK, mình sẽ thử trên terminal như sau:
```shell
GTK_IM_MODULE=ibus chromium # không gõ được tiếng việt với cửa sổ chromium mới hiện lên
# Nhấn Ctrl + C trên terminal để ngắt
GTK_IM_MODULE=xim # gõ được tiếng Việt
```
4. Sau khi thấy rằng việc thay đổi có hiệu lực, bạn thực hiện ghi lại các config vào trong file.
```sh
export GTK_IM_MODULE=xim # đổi thành xim
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
# Dành cho những phần mềm dựa trên qt4
export QT4_IM_MODULE=ibus
# Dành cho những phần mềm dùng thư viện đồ họa clutter/OpenGL
export CLUTTER_IM_MODULE=ibus
export GLFW_IM_MODULE=ibus
```
5. Logout và login trở lại

Vấn đề biến môi trường thực chất là vấn đề của `ibus`, bạn có thể xem thêm tại [wiki về ibus của Arch Linux](https://wiki.archlinux.org/index.php/IBus#Initial_setup)*.

Nếu bạn gặp một lỗi khác mà `ibus-bamboo` gây ra, hãy báo lỗi [tại đây](https://github.com/BambooEngine/ibus-bamboo/issues)