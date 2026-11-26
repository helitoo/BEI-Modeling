# 2. Kết nối Blender với Claude (MCP for Blender)

**MCP** là "cầu nối" giúp Claude điều khiển Blender đang mở trên máy bạn: tạo vật thể, tô màu, chụp ảnh màn hình để tự kiểm tra. Repo này dùng **MCP for Blender** (`mcp-for-blender`).

Có **3 thành phần** cần cài, làm lần lượt:

1. **uv**: công cụ nhỏ giúp chạy cầu nối MCP (cài 1 lần).
2. **Addon trong Blender**: phần nằm trong Blender, nhận lệnh từ Claude.
3. **Khai báo MCP cho Claude**: để Claude biết cách gọi Blender.

Thời gian: khoảng 10–15 phút.

---

## Chuẩn bị

- **Blender** bản 4.x trở lên: tải tại <https://www.blender.org/download/>.
- Đã cài Claude theo [bước 1](01-cai-dat-claude.md).

---

## Bước 1 — Cài `uv`

Mở **PowerShell** (Windows: bấm Start, gõ `PowerShell`, Enter) và dán lệnh:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

macOS / Linux (mở Terminal):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Đóng PowerShell/Terminal rồi mở lại**, gõ:

```powershell
uvx --version
```

Hiện ra số phiên bản (ví dụ `uvx 0.x.x`) là thành công.

> Không dùng `pip install uv`, hãy dùng lệnh chính thức ở trên.

---

## Bước 2 — Cài addon vào Blender

1. **Đóng Blender** nếu đang mở.
2. Trong PowerShell/Terminal, chạy:
   ```powershell
   uvx mcp-for-blender install-addon
   ```
3. Mở Blender → **Edit → Preferences → Add-ons**.
4. Ô tìm kiếm gõ `MCP` → tick bật **"Interface: MCP for Blender"**.
5. Đóng Preferences. Addon tự chạy mỗi khi Blender mở.

> Thấy bảng **MCP** trong thanh bên phải của khung 3D (bấm phím `N` để hiện thanh bên) là addon đã chạy. Nếu bảng có nút **Connect/Start**, bấm vào.

---

## Bước 3 — Khai báo MCP cho Claude

Làm theo đúng cách bạn dùng Claude ở bước 1.

### Claude Code (terminal) hoặc extension VS Code

Chạy một lần trong PowerShell/Terminal:

```powershell
claude mcp add blender --scope user -- uvx mcp-for-blender
```

- `--scope user`: dùng được cho mọi thư mục trên máy. (Bỏ đi nếu chỉ muốn dùng cho thư mục hiện tại.)
- Extension VS Code và tab **Code** của Claude Desktop dùng chung cấu hình này.

Kiểm tra: mở Claude Code, gõ `/mcp` → thấy `blender` trạng thái **connected** là được.

### Claude Desktop (chế độ Chat)

1. Mở Claude Desktop → **Settings** (Cài đặt) → **Developer** → **Edit Config**.
2. File `claude_desktop_config.json` sẽ mở ra. Dán nội dung sau (nếu file đã có nội dung, chỉ thêm phần `"blender": {...}` vào trong `"mcpServers"`):
   ```json
   {
     "mcpServers": {
       "blender": {
         "command": "uvx",
         "args": ["mcp-for-blender"]
       }
     }
   }
   ```
3. Lưu file, **thoát hẳn** Claude Desktop (chuột phải biểu tượng ở khay hệ thống → Quit) rồi mở lại.
4. Biểu tượng công cụ (hình búa/ổ cắm) dưới ô chat có mục **blender** là thành công.

---

## Bước 4 — Thử kết nối

1. **Mở Blender trước** (luôn mở Blender trước khi nhờ Claude dựng model).
2. Trong Claude, gõ:
   ```
   Kiểm tra kết nối Blender và cho tôi biết trong cảnh đang có những gì.
   ```
3. Claude trả lời được tên vật thể trong cảnh (ví dụ `Cube`, `Camera`, `Light`) → **xong!**

---

## Gặp lỗi?

| Hiện tượng | Cách xử lý |
|---|---|
| `uvx` không được nhận ra (`not recognized`) | Đóng và mở lại PowerShell. Vẫn lỗi thì khởi động lại máy. |
| Claude báo không kết nối được Blender | Blender đã mở chưa? Addon đã tick bật chưa? Bấm Connect trong bảng MCP (phím `N`). |
| Claude Desktop không thấy `blender` | Kiểm tra file JSON có sai dấu phẩy/ngoặc không (dán vào <https://jsonlint.com> để kiểm tra). Nhớ thoát hẳn rồi mở lại ứng dụng. |
| Claude Desktop vẫn lỗi dù JSON đúng | Ứng dụng có thể không tìm thấy `uvx`. Chạy `where.exe uvx` trong PowerShell, chép đường dẫn đầy đủ (ví dụ `C:\Users\Ten\.local\bin\uvx.exe`) vào ô `"command"`, đổi `\` thành `\\`. |
| Báo addon cũ/không khớp phiên bản | Chạy lại `uvx mcp-for-blender install-addon`, rồi khởi động lại Blender. |
| Chậm hoặc treo khi dựng | Chỉ mở **một** cửa sổ Blender. Tắt các addon nặng khác. |

> Các tính năng tạo model bằng AI (`generate_3d`) hay thư viện tải sẵn của MCP for Blender có thể tốn credit/API key. Skill của repo này **mặc định dựng thủ công bằng script** nên không cần các tính năng đó.

Tài liệu gốc: <https://github.com/ahujasid/mcp-for-blender>

**Bước tiếp theo:** [Chuyển ảnh thành model 3D](03-chuyen-anh-thanh-3d.md).
