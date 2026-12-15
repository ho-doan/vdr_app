# LinguaCut

[Android và desktop](../../releases)

## CI LinguaCut

Repo này chứa workflow và con trỏ Git submodule `vdr` tới một commit
của repo mã nguồn private. Các lượt build dùng đúng commit đã ghim.
Đẩy thay đổi con trỏ hoặc workflow lên `master` sẽ tạo artifact.
Cũng có thể chạy thủ công trong tab Actions.

Người có quyền đọc repo `ho-doan/vdr` cập nhật con trỏ bằng:

```sh
git submodule update --init -- vdr
git -C vdr fetch origin master
git -C vdr checkout --detach origin/master
git add vdr
```

GitHub Actions dùng deploy key chỉ đọc, lưu dưới tên
`VDR_SOURCE_SSH_KEY` trong environment. Các workflow chỉ chạy trên
`master` của `ho-doan/vdr_app`. Log chi tiết từ bước kiểm thử và build ở trên runner. Desktop tách bước
khôi phục dependency, analyzer, Flutter test và test gói dịch để trạng
thái trên Actions chỉ rõ bước gặp lỗi. Artifact chỉ chứa APK, ZIP và
metadata phát hành. Android và Desktop cache Flutter SDK, các gói Pub
và dependency Cargo theo hệ điều hành, kiến trúc và lockfile. Cargo lưu
cache sau bước tải dependency để lần chạy sau vẫn dùng được khi build lỗi.

- Desktop phát hành qua **LinguaCut Desktop → Run workflow** với
  `publish=true`. Job publish dùng quyền ghi Releases của repo này.
- Android mặc định tạo APK kiểm CI. `mode=signed` và `mode=publish`
  dùng khóa ký hiện hành. Để dùng hai chế độ này trên repo public, cần
  cấu hình `LINGUACUT_ANDROID_KEYSTORE_BASE64`,
  `LINGUACUT_ANDROID_STORE_PASSWORD`, `LINGUACUT_ANDROID_KEY_ALIAS` và
  `LINGUACUT_ANDROID_KEY_PASSWORD` trong
  `linguacut-public-android-release`.
