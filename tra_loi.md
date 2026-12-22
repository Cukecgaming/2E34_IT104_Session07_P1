# P1. Đoán cỡ chữ và bề rộng trên tờ khuyến mãi của siêu thị mini

## 1 & 2. Bảng dự đoán và kết quả đo thực tế

| Phần tử | Dự đoán cỡ chữ (TB / Lớn) | Dự đoán bề rộng (390 / 1280) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Tên siêu thị `.shop-name` | 24px / 30px (1.5rem) | 390 / 1280 (khối kín cha) | như dự đoán | Đúng |
| 2. Dải đầu trang `.banner` (chiều cao) | 16px / 20px (kế thừa từ `html`) | Cao: 211px / 200px (`25vh`) | *(tự đo)* | *(tự đánh giá)* |
| 3. Khung tờ rơi `.flyer` | 18px / 22.5px (`1.125rem`) | 312px / 1024px (`80%` của `body`) | *(tự đo)* | *(tự đánh giá)* |
| 4. `h1` | 36px / 45px (`2em` của `.flyer`) | 312px / 1024px (khối kín `.flyer`) | *(tự đo)* | *(tự đánh giá)* |
| 5. Dòng giảm giá `.deal` | 22.5px / 28.125px (`1.25em` của `.flyer`) | 156px / 512px (`50%` của `.flyer`) | *(tự đo)* | *(tự đánh giá)* |
| 6. Chữ "30%" (`strong`) | 27px / 33.75px (`1.2em` của `.deal`) | *(phần tử nội tuyến, ôm chữ)* | *(tự đo)* | *(tự đánh giá)* |
| 7. Ghi chú `.note` | 14px / 17.5px (`0.875rem`) | 280px / 350px (`20em` của chính `.note`) | *(tự đo)* | *(tự đánh giá)* |
| 8. Mục "Rau ăn lá" (`.aisle > li`) | 19.8px / 24.75px (`1.1em` của `.flyer`) | 272px / 984px *(trừ `padding-left: 40px` mặc định của `ul`)* | *(tự đo)* | *(tự đánh giá)* |
| 9. Mục "Cải ngọt" (`.aisle ul li`) | 21.78px / 27.225px (`1.1em` của `li` cha) | 232px / 944px *(trừ thêm `40px` của `ul` lồng)* | *(tự đo)* | *(tự đánh giá)* |
| 10. Dòng chân trang (`footer p`) | 13px / 13px (`13px` cố định) | 390px / 1280px (khối kín `body`) | *(tự đo)* | *(tự đánh giá)* |

### Chi tiết phép tính (mốc TB = 16px, Lớn = 20px)
- **Phần tử 2 (`.banner`):** `height: 25vh` → khung 390×844: `0.25 × 844 = 211px`; khung 1280×800: `0.25 × 800 = 200px`. Không đặt `font-size` nên kế thừa từ `body`/`html` (16px / 20px).
- **Phần tử 3 (`.flyer`):**
  - Cỡ chữ: `1.125rem` → TB: `1.125 × 16 = 18px` | Lớn: `1.125 × 20 = 22.5px`.
  - Bề rộng: `80%` của `body` → `0.8 × 390 = 312px` | `0.8 × 1280 = 1024px`.
- **Phần tử 4 (`h1`):** `font-size: 2em` tính theo `.flyer` → TB: `2 × 18 = 36px` | Lớn: `2 × 22.5 = 45px`.
- **Phần tử 5 (`.deal`):**
  - Cỡ chữ: `1.25em` tính theo `.flyer` → TB: `1.25 × 18 = 22.5px` | Lớn: `1.25 × 22.5 = 28.125px`.
  - Bề rộng: `50%` của `.flyer` → `0.5 × 312 = 156px` | `0.5 × 1024 = 512px`.
- **Phần tử 6 (Chữ "30%" trong `.deal strong`):** `1.2em` tính theo `.deal` → TB: `1.2 × 22.5 = 27px` | Lớn: `1.2 × 28.125 = 33.75px`.
- **Phần tử 7 (`.note`):**
  - Cỡ chữ: `0.875rem` → TB: `0.875 × 16 = 14px` | Lớn: `0.875 × 20 = 17.5px`.
  - Bề rộng: `20em` tính theo **`font-size` của chính `.note`** → TB: `20 × 14 = 280px` | Lớn: `20 × 17.5 = 350px`. *(Ở