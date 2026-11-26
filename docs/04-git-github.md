# 4. Dùng Git và GitHub (cho người mới)

## Git và GitHub là gì?

- **Git**: chương trình trên máy bạn, ghi lại **lịch sử thay đổi** của thư mục dự án. Mỗi lần "chụp" lại trạng thái gọi là một **commit**. Lỡ làm hỏng file thì quay lại bản cũ được.
- **GitHub**: trang web lưu bản sao thư mục dự án trên mạng (gọi là **repository** hay **repo**). Dùng để sao lưu, chuyển sang máy khác và làm việc nhóm.

Repo của dự án này: <https://github.com/helitoo/BEI-Modeling>

Các từ cần nhớ:

| Từ | Nghĩa |
|---|---|
| **repo** | thư mục dự án được Git quản lý |
| **commit** | một lần lưu lại thay đổi, kèm lời mô tả |
| **push** | đẩy các commit từ máy bạn **lên** GitHub |
| **pull** | kéo thay đổi mới **từ** GitHub về máy bạn |
| **clone** | tải toàn bộ repo từ GitHub về máy lần đầu |
| **branch** | nhánh làm việc riêng; nhánh chính tên là `main` |

Có **3 cách** dùng Git, từ dễ đến khó. Bạn chỉ cần chọn một.

---

## Cách 1 — Nhờ Claude làm (dễ nhất)

Vì bạn đã mở repo bằng Claude, chỉ cần nói:

- `Lưu các thay đổi lên GitHub với mô tả "Thêm model ghế ăn"`
- `Tải thay đổi mới nhất từ GitHub về`
- `Tôi vừa sửa những file nào chưa lưu lên GitHub?`
- `Quay file Prop_3D_Printer.blend về phiên bản hôm qua`

Claude sẽ chạy lệnh Git và hỏi xác nhận trước những việc quan trọng. Bạn vẫn nên đọc qua phần dưới để hiểu Claude đang làm gì.

---

## Cách 2 — Dùng giao diện trong VS Code

### Cài đặt lần đầu
1. Cài **Git**: <https://git-scm.com/downloads> → bấm Next tới hết (giữ lựa chọn mặc định).
2. Mở PowerShell, khai báo tên và email (chỉ làm 1 lần, dùng email tài khoản GitHub):
   ```powershell
   git config --global user.name "Ten Cua Ban"
   git config --global user.email "email-cua-ban@example.com"
   ```
3. Tạo tài khoản GitHub tại <https://github.com> và nhờ chủ repo mời bạn làm **Collaborator** (Settings → Collaborators của repo).

### Tải repo về máy (clone)
1. Mở VS Code → `Ctrl+Shift+P` → gõ **Git: Clone** → dán `https://github.com/helitoo/BEI-Modeling.git`.
2. Chọn thư mục để lưu (ví dụ `D:\PROJECT`) → bấm **Open** khi được hỏi.
3. Lần đầu, VS Code sẽ mở trình duyệt để đăng nhập GitHub → đồng ý.

### Lưu và đẩy thay đổi lên GitHub
1. Bấm biểu tượng **Source Control** ở thanh bên trái (hình 3 chấm nối nhau, hoặc `Ctrl+Shift+G`).
2. Danh sách file đã thay đổi hiện ra (chữ **M** = đã sửa, **U** = file mới).
3. Bấm dấu **+** cạnh file để chọn file cần lưu (hoặc dấu + ở dòng "Changes" để chọn tất cả).
4. Gõ mô tả vào ô **Message**, ví dụ `Thêm model ghế ăn`.
5. Bấm **Commit** → rồi bấm **Sync Changes** (hoặc **Push**) để đẩy lên GitHub.

### Lấy thay đổi mới từ GitHub
Bấm **Sync Changes** / biểu tượng mũi tên xoay tròn ở thanh dưới cùng của VS Code. **Luôn làm việc này trước khi bắt đầu làm**, nhất là khi làm nhóm.

> Có thể dùng **GitHub Desktop** (<https://desktop.github.com>) nếu thích một ứng dụng riêng. Các thao tác giống hệt: chọn file → ghi mô tả → Commit → Push.

---

## Cách 3 — Gõ lệnh (PowerShell / Terminal)

Mở PowerShell tại thư mục repo (`cd D:\PROJECT\bei-modeling`).

| Việc cần làm | Lệnh |
|---|---|
| Tải repo về lần đầu | `git clone https://github.com/helitoo/BEI-Modeling.git` |
| Xem file nào đã thay đổi | `git status` |
| Lấy bản mới nhất từ GitHub | `git pull` |
| Chọn tất cả file thay đổi để lưu | `git add .` |
| Chọn một file | `git add Prop_Dining_Chair.blend` |
| Lưu (commit) kèm mô tả | `git commit -m "Them model ghe an"` |
| Đẩy lên GitHub | `git push` |
| Xem lịch sử | `git log --oneline` |
| Bỏ các sửa đổi chưa commit của một file (**không lấy lại được**) | `git restore ten-file` |

Quy trình hằng ngày chỉ có 4 lệnh:

```powershell
git pull                              # 1. lấy bản mới nhất
# ... làm việc: dựng model, lưu file .blend ...
git add .                             # 2. chọn file
git commit -m "Mo ta ngan gon"        # 3. lưu lại
git push                              # 4. đẩy lên GitHub
```

---

## Lưu ý riêng cho file Blender

- File `.blend` và `.fbx` là **file nhị phân**: Git không gộp được khi hai người cùng sửa một file. **Hai người không sửa cùng một file `.blend` cùng lúc.** Hãy báo nhau trước, hoặc mỗi người làm một món đồ riêng.
- Nếu bị **xung đột (conflict)** ở file `.blend`: chọn giữ bản của bạn hoặc của người kia (không trộn được), hoặc nhờ Claude: `Giải quyết conflict, giữ bản Prop_X.blend của tôi`.
- File `*.blend1` (bản sao lưu tự động của Blender) đã được bỏ qua trong `.gitignore`, không cần xóa tay.
- GitHub giới hạn **100 MB mỗi file**. Model hiện tại chỉ vài trăm KB nên không vấn đề. Nếu sau này có file lớn (texture, scan), dùng **Git LFS** (<https://git-lfs.com>) hoặc nhờ Claude cài đặt.

## Viết mô tả commit thế nào?

Ngắn gọn, nói **đã làm gì**:

- ✅ `Them model ghe an go soi`
- ✅ `Sua mau tu 3 ngan toi hon`
- ✅ `Cap nhat skill: them buoc research`
- ❌ `update`, `sua`, `abc`

## Những điều không nên làm

- Không đưa mật khẩu, API key, file `.env` hay `.claude/settings.local.json` lên GitHub.
- Không dùng `git push --force` trừ khi thật sự hiểu nó làm gì (nó có thể xóa công việc của người khác trên GitHub).
- Không xóa thư mục ẩn `.git`, vì đó là toàn bộ lịch sử của repo.
