## P1. Đoán cỡ chữ và bề rộng trên tờ khuyến mãi của siêu thị mini

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: `px`, `%`, `em`, `rem`, `vh` và phần tử cha của từng đơn vị (Lesson 01)

**Bối cảnh.** Tờ khuyến mãi của siêu thị mini Giỏ Tre do ba người lần lượt sửa CSS, mỗi người quen một đơn vị. Một khách đặt Cỡ chữ: Lớn rồi phàn nàn: chữ to lên chỗ được chỗ không, ghi chú thò ra khỏi khung, mục cấp hai to hơn cấp một.

**Yêu cầu.** Đọc `khuyen-mai.html` và `css/style.css`, chưa mở trình duyệt:

1. Với 10 phần tử ở bảng dưới, dự đoán cỡ chữ ở cỡ Trung bình và cỡ Lớn, bề rộng ở khung nhìn 390 x 844 và 1280 x 800 (dải đầu trang: chiều cao). Ghi phép tính.
2. Đo bằng ngăn Computed ở chế độ thiết bị, cả hai mức cỡ chữ; đánh dấu dự đoán sai và giải thích.
3. Phần tử nào không lớn theo cài đặt cỡ chữ; bề rộng của phần tử nào lại đổi theo cài đặt cỡ chữ? Vì sao?
4. Viết lại các khai báo cần sửa để chữ lớn đều theo cài đặt, mục cấp hai không lớn hơn cấp một, ghi chú không thò khỏi khung; nêu đơn vị đã chọn.

Tệp phát: `P1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `khuyen-mai.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng 1 là mẫu, đã đo) và câu trả lời ý 3, 4.

| Phần tử | Dự đoán cỡ chữ (TB / Lớn) | Dự đoán bề rộng (390 / 1280) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Tên siêu thị `.shop-name` | 24px / 30px (1.5rem) | 390 / 1280 (khối kín cha) | như dự đoán | Đúng |
| 2. Dải đầu trang `.banner` (chiều cao); 3. Khung tờ rơi `.flyer`; 4. `h1`; 5. Dòng giảm giá `.deal`; 6. Chữ "30%"; 7. Ghi chú `.note`; 8. Mục "Rau ăn lá"; 9. Mục "Cải ngọt"; 10. Dòng chân trang | ... | ... | ... | ... |
