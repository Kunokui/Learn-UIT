# Learn-UIT

Kho lưu các file HTML (artifact) để ôn tập các môn học tại UIT.

## Cách dùng

- Bỏ file `.html` vào repo (có thể chia thư mục theo môn, ví dụ `CTDL/`, `OOP/`...).
- Commit và push:

```bash
git add .
git commit -m "Thêm bài ôn tập"
git push
```

- Xem online qua GitHub Pages: https://kunokui.github.io/Learn-UIT/
  Trang chủ tự liệt kê mọi file `.html` trong repo.

- Trang chủ đọc danh sách bài từ GitHub API, nhưng API chỉ cho 60 lượt/giờ mỗi IP.
  Khi hết lượt, trang chủ dùng `files.json` thay thế. Khi thêm hoặc đổi tên bài, cập nhật lại file này:

```bash
node -e "const l=require('child_process').execSync('git -c core.quotepath=off ls-files',{encoding:'utf8'}).split('\n').filter(p=>/\.html$/i.test(p)&&p!=='index.html').sort();require('fs').writeFileSync('files.json',JSON.stringify(l,null,1)+'\n')"
```
