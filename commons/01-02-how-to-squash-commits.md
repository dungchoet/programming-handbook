# Gộp commit

Dùng `git reset --soft` để đưa nhánh về một commit cũ nhưng giữ nguyên thay đổi trong staging area, rồi commit lại một lần.

Trước khi làm, chạy `git log --oneline`:

```
d4e5f6a (HEAD) sửa lỗi chính tả
b2c3d4e thêm kiểm tra đầu vào
9a8b7c6 thêm form đăng nhập
1f2e3d4 khởi tạo dự án
```

Mục tiêu: gộp 3 commit trên cùng.

## Cách 1: dùng `HEAD~N`

`N` là **số commit cần gộp**.

```
git reset --soft HEAD~3
git commit -m "feat: thêm đăng nhập"
```

## Cách 2: dùng mã commit

Chọn mã của commit **ngay trước** nhóm cần gộp (commit này được giữ nguyên).

```
git reset --soft 1f2e3d4
git commit -m "feat: thêm đăng nhập"
```

## Lưu ý

- Thay đổi đang có sẵn trong staging area cũng bị gộp vào.
- Nếu đã push, phải chạy `git push --force-with-lease`. Tránh làm vậy trên nhánh dùng chung.
- Lỡ tay: quay lại bằng `git reset --soft ORIG_HEAD`, hoặc tìm mã cũ bằng `git reflog`.
