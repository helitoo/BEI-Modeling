# BEI-Modeling

Kho lưu trữ các model 3D nội thất/đồ gia dụng (prop) được dựng trong **Blender** từ **ảnh 2D**, với sự trợ giúp của **Claude** qua kết nối **MCP for Blender**. Các model được chuẩn hóa (đơn vị mét, pivot ở đáy, scale = 1) để dùng tiếp trong **Unity**.

Bạn chỉ cần: đưa ảnh món đồ cho Claude → Claude tự tìm hiểu mẫu mã trên internet, hỏi bạn vài câu nếu thiếu thông tin → dựng model trong Blender → tự kiểm tra lại với ảnh gốc.

---

## Bắt đầu từ đâu?

Làm lần lượt theo thứ tự sau (mỗi tài liệu viết cho người **không cần biết lập trình**):

| # | Tài liệu | Nội dung |
|---|---|---|
| 1 | [Cài đặt và mở Claude](docs/01-cai-dat-claude.md) | Mở repo này bằng Claude Desktop, Claude Code (terminal) hoặc extension Claude trong VS Code |
| 2 | [Kết nối Blender với Claude (MCP)](docs/02-ket-noi-blender-mcp.md) | Cài `uv`, cài addon MCP for Blender, nối Blender với Claude |
| 3 | [Chuyển ảnh thành model 3D](docs/03-chuyen-anh-thanh-3d.md) | Quy trình làm việc, mẫu câu lệnh (prompt), lưu file, đưa sang Unity |
| 4 | [Dùng Git và GitHub](docs/04-git-github.md) | Lưu lịch sử, đẩy file lên GitHub, tải về máy khác, làm việc nhóm |

---

## Cấu trúc thư mục

```
BEI-Modeling/
├── README.md                     ← bạn đang đọc
├── docs/                         ← tài liệu hướng dẫn
├── .claude/skills/
│   └── image-to-3d-blender-unity/SKILL.md   ← "kỹ năng" Claude dùng để dựng model
├── .agents/skills/
│   └── image-to-3d-blender-unity/SKILL.md   ← bản sao cùng nội dung cho các AI agent khác
├── Prop_<Ten_Mon_Do>.blend       ← file Blender gốc (mở bằng Blender)
└── Prop_<Ten_Mon_Do>.fbx         ← file xuất ra để kéo vào Unity
```

> Hai file `SKILL.md` phải **giống hệt nhau**. Khi sửa một file, hãy chép nội dung sang file còn lại.

## Danh sách model hiện có

| Model | File |
|---|---|
| Máy in 3D | `Prop_3D_Printer` |
| Máy điều hòa | `Prop_Air_Conditioner` |
| Máy pha cà phê (nhiều phiên bản thử nghiệm theo AI) | `Prop_Coffee_Maker_*` |
| Bàn tứ giác (thường / màu tối) | `Prop_Quadrilateral_Table`, `Prop_Quadrilateral_Table_Darker` |
| Tủ 3 ngăn (thường / màu tối) | `Prop_Three_Compartments_Cabinet`, `Prop_Three_Compartments_Cabinet_Darker` |

## Quy ước đặt tên file

- Bắt đầu bằng `Prop_`, các từ viết hoa chữ cái đầu, nối bằng dấu gạch dưới: `Prop_Dining_Chair.blend`.
- Biến thể thêm hậu tố: `_Darker`, `_Oak`, `_V2`...
- Không dùng dấu cách, không dùng tiếng Việt có dấu trong tên file.
- File `*.blend1` là bản sao lưu tự động của Blender, **không** đưa lên GitHub (đã chặn trong `.gitignore`).
