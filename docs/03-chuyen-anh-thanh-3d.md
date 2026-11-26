# 3. Chuyển ảnh thành model 3D trong Blender

Tài liệu này hướng dẫn cách nhờ Claude dựng một món nội thất/đồ gia dụng từ ảnh, dùng skill `image-to-3d-blender-unity` có sẵn trong repo.

**Yêu cầu trước:** đã mở repo bằng Claude ([bước 1](01-cai-dat-claude.md)) và đã kết nối Blender ([bước 2](02-ket-noi-blender-mcp.md)).

---

## Quy trình tổng quan

```
 Bạn đưa ảnh  ──►  Claude tìm hiểu mẫu mã trên internet  ──►  Claude hỏi bạn (nếu thiếu thông tin)
                                                                       │
 Báo cáo kết quả ◄── Tự so sánh với ảnh gốc, sửa ◄── Dựng khối, tô màu trong Blender ◄─┘
```

Cụ thể, Claude sẽ:

1. **Kiểm tra** Blender đã kết nối chưa.
2. **Research trên internet**: tìm mẫu đồ tương tự để biết kích thước thật, cấu tạo các phần ảnh không thấy (mặt sau, đáy), tên màu và chất liệu (gỗ, inox, nhựa, kính...).
3. **Hỏi bạn** tối đa 4 câu ngắn nếu còn thiếu thông tin quan trọng, mỗi câu có sẵn gợi ý mặc định.
4. Hiển thị **Hồ sơ món đồ**: loại, kích thước, chất liệu, màu, các giả định.
5. **Phân tích ảnh**: tỷ lệ, các bộ phận, đo mã màu Hex.
6. **Dựng model** trong Blender: khối thô → chi tiết → màu phẳng + độ bóng theo chất liệu.
7. **Tự kiểm tra**: chụp model theo góc ảnh gốc, so hình dáng và màu, sửa tối đa 2 vòng.
8. **Báo cáo**: kích thước, số tam giác, bảng màu, nguồn tham khảo, các sai lệch còn lại.

Model được để lại trong Blender (collection `Model`). Claude **không tự lưu hay xuất file** trừ khi bạn yêu cầu.

---

## Bước 1 — Chuẩn bị ảnh

- Lưu ảnh vào máy, tốt nhất đặt trong thư mục repo (ví dụ tạo thư mục `references/`).
- Ảnh tốt: **chụp chính diện hoặc góc 3/4**, nền đơn giản, đủ sáng, thấy rõ toàn bộ món đồ.
- Có thêm ảnh góc khác (bên hông, mặt sau) càng tốt.
- Tránh: ảnh bị cắt mất phần, ánh đèn vàng/xanh quá mạnh (làm sai màu), góc chụp quá nghiêng.

## Bước 2 — Mở Blender

Mở Blender (cảnh mặc định có Cube là được, Claude sẽ tự dọn). Kiểm tra addon MCP đang chạy.

## Bước 3 — Gửi yêu cầu cho Claude

Càng cung cấp nhiều thông tin, Claude càng ít phải hỏi lại. Các mẫu câu:

**Tối thiểu:**
```
Dựng model 3D từ ảnh D:\PROJECT\bei-modeling\references\ghe-an.jpg
```

**Đầy đủ (khuyên dùng):**
```
Dựng model 3D ghế ăn từ ảnh references\ghe-an.jpg.
- Kích thước: cao 0.85 m, rộng 0.45 m, sâu 0.5 m
- Chất liệu: khung gỗ sồi mờ, mặt ngồi bọc vải xám
- Không cần bộ phận cử động
```

**Có tên mẫu cụ thể** (Claude sẽ tra thông số chính xác hơn):
```
Ảnh references\tu-3-ngan.png là tủ 3 ngăn kiểu IKEA MALM. Dựng model, ngăn kéo cần mở được trong Unity.
```

**Không muốn bị hỏi:**
```
Dựng model từ ảnh references\den-ban.jpg, bạn tự quyết các thông số còn thiếu, đừng hỏi lại.
```

**Làm biến thể màu từ model có sẵn:**
```
Mở Prop_Quadrilateral_Table.blend, tạo bản màu gỗ óc chó tối và lưu thành Prop_Quadrilateral_Table_Darker.blend
```

## Bước 4 — Trả lời câu hỏi của Claude

Nếu Claude hỏi, chỉ cần trả lời ngắn hoặc chọn gợi ý có sẵn. Ví dụ Claude hỏi:

> 1. Kích thước thật khoảng bao nhiêu? (Mặc định theo mẫu tương tự: cao 0.75 × rộng 1.2 × sâu 0.6 m)
> 2. Mặt bàn là gỗ mờ hay sơn bóng? (Mặc định: gỗ mờ)

Bạn trả lời: `1 đúng, 2 sơn bóng`. Hoặc `dùng mặc định hết`.

## Bước 5 — Xem kết quả và góp ý

- Xem model trong Blender (giữ chuột giữa để xoay, cuộn để phóng to).
- Muốn sửa, nói rõ chỗ cần sửa, ví dụ:
  - `Chân bàn mảnh hơn một chút, khoảng 4 cm`
  - `Màu thân tủ tối hơn, gần #5A3E2B`
  - `Tay nắm làm bằng inox bóng`

## Bước 6 — Lưu và xuất file

Khi đã ưng ý, yêu cầu Claude:

```
Lưu file thành Prop_Dining_Chair.blend trong thư mục repo và xuất thêm Prop_Dining_Chair.fbx cho Unity.
```

Hoặc tự làm trong Blender:
- Lưu: **File → Save As** → đặt tên theo quy ước `Prop_<Ten_Mon_Do>.blend`.
- Xuất FBX: **File → Export → FBX (.fbx)**, tick **Limit to: Selected Objects** nếu chỉ muốn xuất món đồ.

Sau đó lưu lên GitHub theo [hướng dẫn Git](04-git-github.md).

## Đưa vào Unity

1. Kéo file `.fbx` (hoặc `.blend`) vào thư mục `Assets` của dự án Unity.
2. Model đã đúng đơn vị mét và pivot ở đáy, đặt thẳng vào cảnh.
3. Unity thường chỉ nhận đúng **màu**. Nếu cần độ bóng/kim loại/trong suốt, chỉnh lại trong material Unity theo bảng thông số Claude báo cáo:
   - **Smoothness ≈ 1 − Roughness**
   - **Metallic** giữ nguyên
   - Vật trong suốt: đổi **Surface Type = Transparent**, chỉnh Alpha của màu.

---

## Mẹo để kết quả tốt hơn

- Món đồ **càng đơn giản** (bàn, tủ, kệ) kết quả càng sát. Đồ hữu cơ phức tạp (tượng, cây) khó dựng thủ công hơn.
- Mỗi lần chỉ dựng **một món đồ**.
- Nếu biết tên mẫu/hãng, hãy nói, vì Claude tra được kích thước chính xác.
- Model dùng **màu phẳng**, không có vân gỗ hay texture. Đây là chủ đích để nhẹ và gọn cho Unity.
- Cuộc trò chuyện quá dài làm Claude chậm. Dựng xong một món thì bắt đầu cuộc trò chuyện mới (`/clear` hoặc New chat).
