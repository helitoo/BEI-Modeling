# 1. Cài đặt và mở Claude với repo này

Repo này có sẵn một "kỹ năng" (skill) tên `image-to-3d-blender-unity` nằm trong thư mục `.claude/skills/`. Khi bạn mở **đúng thư mục repo** bằng Claude, Claude sẽ tự đọc kỹ năng này và biết cách dựng model nội thất từ ảnh.

Có 3 cách dùng. Chọn **một** cách phù hợp với bạn:

| Cách | Phù hợp với | Độ khó |
|---|---|---|
| **A. Claude Desktop** (ứng dụng trên máy tính) | Người mới, thích giao diện cửa sổ | Dễ nhất |
| **B. Extension Claude trong VS Code** | Người đã dùng VS Code, muốn xem file song song | Dễ |
| **C. Claude Code trong terminal** | Người quen gõ lệnh | Trung bình |

Cả ba cách đều cần một **tài khoản Claude** (gói Pro, Max, Team hoặc Enterprise để dùng Claude Code). Đăng ký tại <https://claude.ai>.

> **Trước tiên:** tải repo về máy (xem [Hướng dẫn Git & GitHub](04-git-github.md), mục "Tải repo về máy"), hoặc nếu bạn đã có thư mục sẵn thì nhớ đường dẫn, ví dụ `D:\PROJECT\bei-modeling`.

---

## A. Claude Desktop

### Cài đặt
1. Vào <https://claude.ai/download>, tải bản cho **Windows** hoặc **macOS**.
2. Chạy file cài đặt, mở ứng dụng và đăng nhập tài khoản Claude.

### Mở repo
Claude Desktop có hai chế độ:

- **Chat**: trò chuyện thông thường. Chế độ này **không** đọc được thư mục trên máy bạn, nên không tự thấy skill của repo.
- **Code** (tab "Code" ở thanh bên/trên cùng): chạy Claude Code ngay trong ứng dụng, làm việc trực tiếp với thư mục trên máy. **Hãy dùng chế độ này.**

Các bước:
1. Bấm sang tab **Code**.
2. Chọn **thư mục làm việc** (nút chọn folder) → trỏ tới thư mục repo, ví dụ `D:\PROJECT\bei-modeling`.
3. Gõ yêu cầu vào ô chat, ví dụ: `Dựng model 3D từ ảnh D:\anh\ghe-go.jpg`.
4. Lần đầu Claude muốn chạy lệnh hoặc sửa file, ứng dụng sẽ hỏi quyền → bấm **Allow** (Cho phép).

> Không muốn làm việc trong thư mục repo này? Xem mục [D. Cài skill vào Claude Desktop](#d-cài-skill-vào-claude-desktop-không-dùng-repo-làm-thư-mục-làm-việc) ở cuối trang.

---

## B. Extension Claude trong VS Code

### Cài đặt
1. Cài **VS Code** tại <https://code.visualstudio.com> (nếu chưa có).
2. Mở VS Code → bấm biểu tượng **Extensions** ở thanh bên trái (hoặc `Ctrl+Shift+X`).
3. Tìm **"Claude Code"** (nhà phát hành: **Anthropic**) → bấm **Install**.
4. Sau khi cài, biểu tượng Claude xuất hiện ở thanh bên/góc trên. Bấm vào và đăng nhập tài khoản Claude.

### Mở repo
1. Trong VS Code: **File → Open Folder...** → chọn thư mục repo `bei-modeling`.
2. Mở khung Claude (bấm biểu tượng Claude, hoặc `Ctrl+Shift+P` → gõ `Claude Code: Open`).
3. Gõ yêu cầu như bình thường. Có thể kéo thả file ảnh từ cây thư mục vào ô chat.

Ưu điểm: bạn thấy cây thư mục, tài liệu và các thay đổi Claude làm (hiện dạng so sánh trước/sau) ngay trong cùng cửa sổ.

---

## C. Claude Code trong terminal

### Cài đặt
Mở **PowerShell** (Windows) hoặc **Terminal** (macOS) và chạy lệnh cài đặt chính thức theo hướng dẫn tại
<https://docs.claude.com/en/docs/claude-code/setup>. Thông thường:

- **Windows (PowerShell):**
  ```powershell
  irm https://claude.ai/install.ps1 | iex
  ```
- **macOS / Linux:**
  ```bash
  curl -fsSL https://claude.ai/install.sh | bash
  ```

Đóng và mở lại terminal, gõ `claude --version` để kiểm tra đã cài thành công.

### Mở repo
```powershell
cd D:\PROJECT\bei-modeling
claude
```
Lần đầu chạy, Claude sẽ mở trình duyệt để bạn đăng nhập. Sau đó gõ yêu cầu ngay trong terminal.

Một số lệnh hữu ích trong Claude Code:

| Gõ | Tác dụng |
|---|---|
| `/mcp` | Xem các kết nối MCP (kiểm tra Blender đã kết nối chưa) |
| `/clear` | Bắt đầu cuộc trò chuyện mới |
| `/help` | Xem trợ giúp |
| `Esc` | Dừng Claude khi đang làm |
| `Ctrl+C` hai lần | Thoát |

---

## Kiểm tra Claude đã nhận skill chưa

Ở bất kỳ cách nào (A, B, C), gõ:

```
Bạn có skill nào để dựng model 3D từ ảnh không?
```

Claude trả lời có nhắc đến **image-to-3d-blender-unity** là đã đúng. Nếu không, kiểm tra lại bạn đã mở **đúng thư mục repo** (thư mục có chứa `.claude`), hoặc đã cài skill theo mục D bên dưới.

---

## D. Cài skill vào Claude Desktop (không dùng repo làm thư mục làm việc)

Dùng mục này khi bạn muốn để file model ở **thư mục khác** (ví dụ thư mục dự án Unity), hoặc muốn dùng skill trong **chế độ Chat** của Claude Desktop. Repo này chỉ còn là nơi lấy skill.

File cần lấy: [`.claude/skills/image-to-3d-blender-unity/SKILL.md`](../.claude/skills/image-to-3d-blender-unity/SKILL.md). Nếu chưa tải repo về máy, mở link đó trên GitHub → bấm nút **Download raw file** (biểu tượng mũi tên tải xuống) để tải riêng file này.

Có hai cách. Chọn theo chế độ bạn dùng:

| Bạn dùng | Cách cài |
|---|---|
| Chế độ **Chat** của Claude Desktop (hoặc claude.ai trên web) | **D1. Tải skill lên dạng file .zip** |
| Tab **Code** của Claude Desktop, Claude Code hoặc VS Code, với **thư mục bất kỳ** | **D2. Chép skill vào thư mục skill cá nhân** |

### D1. Tải skill lên (chế độ Chat)

1. **Tạo file zip đúng cấu trúc.** Trong zip phải có **một thư mục** tên `image-to-3d-blender-unity`, bên trong là `SKILL.md`:
   ```
   image-to-3d-blender-unity.zip
   └── image-to-3d-blender-unity/
       └── SKILL.md
   ```
   - Tạo thư mục mới tên `image-to-3d-blender-unity` (ví dụ trên Desktop), chép file `SKILL.md` vào đó.
   - Chuột phải **vào thư mục** đó (không phải vào file bên trong) → **Compress to ZIP file** (Windows 11), hoặc **Send to → Compressed (zipped) folder** (Windows 10), hoặc **Compress** (macOS).

   Hoặc chạy lệnh sau trong PowerShell tại thư mục repo (tạo sẵn file zip trên Desktop):
   ```powershell
   tar.exe -a -c -f "$HOME\Desktop\image-to-3d-blender-unity.zip" -C .claude\skills image-to-3d-blender-unity
   ```
   (Không dùng `Compress-Archive` của PowerShell 5.1: lệnh này ghi đường dẫn bên trong zip bằng dấu `\`, có thể khiến trang tải skill không nhận ra thư mục.)
2. Mở Claude Desktop → **Settings** (Cài đặt) → **Capabilities**. Bật **Code execution and file creation**, vì skill cần quyền này.
3. Ở mục **Skills** (cùng trang Capabilities; một số phiên bản đặt ở **Customize → Skills**), bấm **Upload skill** → chọn file `image-to-3d-blender-unity.zip`.
4. Skill xuất hiện trong danh sách → bật công tắc cạnh tên skill.
5. Cài MCP Blender cho chế độ Chat theo [bước 2, mục "Claude Desktop (chế độ Chat)"](02-ket-noi-blender-mcp.md#claude-desktop-chế-độ-chat). Thiếu bước này, skill không điều khiển được Blender.

Khi dùng:
- Kéo thả **ảnh** vào ô chat cùng yêu cầu, ví dụ: `Dựng model 3D ghế này trong Blender`.
- Chế độ Chat **không tự đọc được thư mục trên máy bạn**, chỉ thấy ảnh bạn kéo vào chat. Để Claude nạp ảnh vào Blender làm nền tham chiếu, hãy gửi kèm đường dẫn đầy đủ của ảnh trên máy, ví dụ `D:\anh\ghe.jpg`.
- Muốn lưu file `.blend`, nói rõ đường dẫn: `Lưu vào D:\Models\Prop_Chair.blend`.

> Gói Free có thể chưa hỗ trợ Skills. Nếu không thấy mục Skills, kiểm tra gói tài khoản hoặc dùng cách D2.

### D2. Chép vào thư mục skill cá nhân (tab Code / Claude Code / VS Code)

Claude Code tự đọc các skill trong thư mục cá nhân `~/.claude/skills/` ở **mọi** thư mục làm việc.

1. Mở File Explorer, dán vào thanh địa chỉ rồi Enter:
   ```
   %USERPROFILE%\.claude
   ```
   (macOS: Finder → `Cmd+Shift+G` → `~/.claude`). Nếu chưa có thư mục `skills` thì tạo mới.
2. Trong `skills`, tạo thư mục `image-to-3d-blender-unity` và chép file `SKILL.md` vào. Kết quả:
   ```
   C:\Users\<TenBan>\.claude\skills\image-to-3d-blender-unity\SKILL.md
   ```
   Hoặc chạy lệnh trong PowerShell tại thư mục repo:
   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.claude\skills\image-to-3d-blender-unity" | Out-Null
   Copy-Item .claude\skills\image-to-3d-blender-unity\SKILL.md "$HOME\.claude\skills\image-to-3d-blender-unity\" -Force
   ```
3. Mở tab **Code** trong Claude Desktop (hoặc Claude Code/VS Code), chọn **thư mục bất kỳ**, ví dụ thư mục dự án Unity của bạn.
4. Kiểm tra bằng câu hỏi ở mục "Kiểm tra Claude đã nhận skill chưa" phía trên.

MCP Blender khai báo bằng `--scope user` ở [bước 2](02-ket-noi-blender-mcp.md) đã dùng được cho mọi thư mục, không cần làm lại.

### Cập nhật skill khi repo có phiên bản mới

Skill đã cài **không tự cập nhật** theo repo.
- **D1:** tải file `SKILL.md` mới, nén zip lại theo bước 1, vào Settings → Skills, xóa skill cũ rồi tải bản mới lên.
- **D2:** chạy lại lệnh `Copy-Item` ở bước 2 (sau khi `git pull` repo), hoặc chép đè file `SKILL.md`.

> Nếu bạn vừa cài skill cá nhân (D2) **vừa** mở repo này làm thư mục làm việc, Claude thấy hai skill trùng tên. Lúc đó bản trong thư mục cá nhân được ưu tiên, nên nhớ cập nhật nó.

**Bước tiếp theo:** [Kết nối Blender với Claude](02-ket-noi-blender-mcp.md).
