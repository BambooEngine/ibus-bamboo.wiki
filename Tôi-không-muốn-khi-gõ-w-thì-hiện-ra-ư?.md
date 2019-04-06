Nếu đang dùng kiểu gõ Telex bạn làm như sau:\
Vào mục Kiểu gõ, chọn Tự định nghĩa kiểu gõ hoặc chạy lệnh `nano ~/.config/ibus-bamboo/ibus-bamboo.config.json`\
Trong cửa sổ soạn thảo, tìm trong block `InputMethodDefinitions` -> `Telex` thay thế dòng \
`"w": "UOA_ƯƠĂ",`\
thành\
`"w": "OUA_ƠƯĂ",`\
(lưu ý dấu phẩy ở cuối) và lưu lại cấu hình này. Các kiểu gõ khác làm tương tự.