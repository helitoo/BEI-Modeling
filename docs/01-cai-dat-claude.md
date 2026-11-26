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

> Nếu bạn chỉ muốn dùng chế độ **Chat**: có thể nén thư mục `.claude/skills/image-to-3d-blender-unity` thành file `.zip` và tải lên trong **Settings → Capabilities → Skills** (tên mục có thể khác chút tùy phiên bản). Tuy vậy, chế độ Code vẫn được khuyên dùng vì Claude đọc được ảnh và lưu file trực tiếp trên máy.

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

Claude trả lời có nhắc đến **image-to-3d-blender-unity** là đã đúng. Nếu không, kiểm tra lại bạn đã mở **đúng thư mục repo** (thư mục có chứa `.claude`).

**Bước tiếp theo:** [Kết nối Blender với Claude](02-ket-noi-blender-mcp.md).
