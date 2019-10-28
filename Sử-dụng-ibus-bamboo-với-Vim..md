Các bạn dùng Vim mà bật bộ gõ tiếng Việt chắc cũng sẽ gặp những hành vi không mong muốn như `dd` không xóa dòng mà gửi thẳng chữ `đ` vào buffer. Thực chất khi sử dụng Vim, các bạn chỉ mong muốn gõ tiếng Việt trong insert mode. Do đó, cách giải quyết cơ bản nhất là chuyển bộ gõ sang tiếng Anh trong các mode khác và bật lại khi vào insert mode.

```viml
""" Ibus engine
function! IbusOff()
    " Lưu engine hiện tại
    let g:ibus_prev_engine = system('ibus engine')
    " Chuyển sang engine tiếng Anh
    execute 'silent !ibus engine xkb:us::eng'
endfunction
function! IbusOn()
    " Khôi phục lại engine
    execute '!' . 'ibus engine ' . g:ibus_prev_engine
endfunction
autocmd InsertEnter * call IbusOn()
autocmd InsertLeave * call IbusOff()
call IbusOff()
```

Có thể bạn sẽ vô tình ấn chuyển engine nhầm trong normal mode, và bạn muốn vim sử dụng engine đó luôn, nếu vậy chỉ việc chỉnh sứa đoạn mã trên như sau:
```viml
""" Ibus engine
function! IbusOff()
    " Lưu engine hiện tại
    let g:ibus_prev_engine = system('ibus engine')
    " Chuyển sang engine tiếng Anh
    execute 'silent !ibus engine xkb:us::eng'
endfunction
function! IbusOn()
    let l:current_engine = system('ibus engine')
    " nếu engine được set trong normal mode thì
    " lúc vào insert mode duùn luôn engine đó
    if l:current_engine !~? 'xkb:us::eng'
        let g:ibus_prev_engine = l:current_engine
    endif
    " Khôi phục lại engine
    execute '!' . 'ibus engine ' . g:ibus_prev_engine
endfunction
autocmd InsertEnter * call IbusOn()
autocmd InsertLeave * call IbusOff()
call IbusOff()
```

**Lưu ý:**
 
1. Đoạn mã này không giúp bạn tự chuyển về engine tiếng Anh khi bạn focus sang một cửa sổ khác, bật bộ gõ lên rồi quay trở lại vim
2. Nếu bạn không muốn tình huống như lưu ý (1), bạn có thể tắt tính năng chia sẻ engine giữa mọi cửa số trong phần cài đặt ibus. Tuy nhiên trong quá trình sử dụng mình thấy việc tắt tính năng này đi khiến cho ibus có hành vi thất thường.