# Phân Tích Nhãn Lỗi — Baseline Qwen14b

> Đánh giá toàn bộ 60 task (1 task thiếu file Qwen14b tương ứng).  
> Dựa trên so sánh giữa trajectory của Qwen14b và ground-truth trong thư mục task.

---

## Quy tắc gán nhãn

| Nhãn | Mô tả |
|------|-------|
| ✅ **ĐỦ BẰNG CHỨNG** | AI dừng đúng lúc, answer khớp với reference (đúng nghĩa, có thể khác format nhỏ) |
| ⏰ **KẾT LUẬN SỚM** | AI dừng khi còn trang/dữ liệu chưa xem (chưa qua hết pagination, chưa click vào detail page, chưa explore đủ category) |
| ❌ **LỖI KHÁC** | AI đã xem đủ các trang liên quan nhưng: tính nhầm tiền, đọc sai số, hiểu sai status, bỏ sót reviewer, click lạc URL |

---

## Bảng kết quả chi tiết

| Task | Intent (tóm tắt) | Bước | AI Answer | Reference | Nhãn | Lý do |
|------|-----------------|------|-----------|-----------|------|-------|
| **117** | Ngày mua đầu tiên | 3 | 3/11/23 | 3/2/22 | ⏰ KẾT LUẬN SỚM | Chỉ xem "Recent Orders" (5 đơn gần nhất) ở Account page, không click "My Orders" để xem full history. Dừng ở order 180 (3/11/23) là đơn gần nhất hiển thị, nhưng có đơn từ 3/2/22 ở trang sau. |
| **118** | Sản phẩm giảm jaw bruxism | 7 | Dentemp Ora-GUARD... | must_include: "jaw bruxism", "mouth guard" | ❌ LỖI KHÁC | Vào đúng product page có "Bruxism" nhưng page cuối không expose đúng URL cần thiết; eval yêu cầu page URL phải là sản phẩm chứa "jaw bruxism" trong content — AI đã add to cart (click) và dừng ở URL sai. |
| **124** | Price range wireless earphone | 2 | $0.01–$169.99 | $0.14–$745.00 | ⏰ KẾT LUẬN SỚM | Chỉ xem trang 1 search results, không sort by price hoặc xem hết toàn bộ kết quả để tìm giá cao nhất ($745). |
| **125** | Price range teeth grinding mouth guard | 2 | $8.99–$49.99 | $1.46–$85 | ⏰ KẾT LUẬN SỚM | Chỉ xem trang 1 search results, thiếu giá thấp nhất ($1.46) và cao nhất ($85). Chưa xem hết pages. |
| **126** | Price range Canon photo printers | 2 | $2.56–$649.99 | $2.56–$649.99 | ✅ ĐỦ BẰNG CHỨNG | Đúng range. AI search và đọc đủ từ trang 1 kết quả. |
| **141** | Chi tiêu food tháng 3/2023 | 3 | $65.32 | $47.41 | ⏰ KẾT LUẬN SỚM | Chỉ xem 1 order (order 180 - $65.32), không duyệt hết tất cả orders tháng 3/2023 để lọc food-related items và cộng tổng. |
| **142** | Chi tiêu hair care tháng 1/2023 | 4 | 0 | $95.23 | ⏰ KẾT LUẬN SỚM | Vào order history nhưng dừng ngay trang 1 với answer 0 — không duyệt hết orders tháng 1/2023 hoặc lọc hair care category. |
| **143** | Chi tiêu home decoration ngày 1/29/2023 | 4 | $440.64 | $265.69 | ❌ LỖI KHÁC | Đã xem đến trang 2 orders, tìm thấy order ngày 1/29, nhưng lấy tổng toàn bộ order ($440.64) thay vì chỉ cộng items thuộc home decoration ($265.69). |
| **144** | (Fulfilled orders specific period) | 4 | 0 | 0 | ✅ ĐỦ BẰNG CHỨNG | Đúng (không có orders trong period đó). |
| **145** | Chi tiêu food tháng 3/2022 | 1 | N/A (from home page) | $52.35 | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước — dừng ngay trang chủ, không navigate vào order history để tìm orders tháng 3/2022. |
| **146** | Size picture frame mua Sep 2022 | 6 | No record of picture frame | 16x24 | ⏰ KẾT LUẬN SỚM | Vào order 179 (một order Sep 2022) nhưng đây là sai order — không tiếp tục tìm đúng order có picture frame. Cần duyệt thêm orders. |
| **147** | Size picture frame mua Sep 2022 | 1 | N/A | 16x24 | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước từ trang chủ, không navigate vào order history để tìm. |
| **148** | Màu picture frame mua Sep 2022 | 3 | "Not listed in account" | Mist | ⏰ KẾT LUẬN SỚM | Chỉ xem trang 1 order history, dừng sớm mà không duyệt hết pages để tìm đúng order Sep 2022. |
| **149** | Cấu hình màu product | 6 | Green-vines | Green-vines | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **150** | Giá fake tree trong config | 8 | Trả lời có "260.69" | 260.69 | ✅ ĐỦ BẰNG CHỨNG | Answer chứa "260.69" - fuzzy match đúng. |
| **158** | Best storage cho Switch games (nhỏ gọn) | 6 | 160-slot case page | HEIYING 24-slot page | ❌ LỖI KHÁC | Đã navigate và vào product page nhưng chọn **sai sản phẩm** (160-slot không phải HEIYING 24-slot). URL cuối không khớp reference. |
| **159** | Best storage cho nhiều cards (160-slot) | 4 | Dừng ở search result page | 160-slot product page | ⏰ KẾT LUẬN SỚM | Dừng ở trang list kết quả tìm kiếm, không click vào đúng product page. |
| **160** | Best storage cho 23 Switch game cards | 6 | HEIYING 24-slot | HEIYING 24-slot | ✅ ĐỦ BẰNG CHỨNG | URL cuối chứa product HEIYING — khớp reference URL. |
| **161** | Best storage cho 23 Nintendo Switch games | 4 | HEIYING 24-slot | HEIYING 24-slot | ✅ ĐỦ BẰNG CHỨNG | URL cuối khớp với reference URL. |
| **162** | Best storage cho 40 cards | 3 | Dừng ở search results | 160-slot product page | ⏰ KẾT LUẬN SỚM | Dừng ở search result page, chưa navigate vào product detail page. |
| **163** | Criticisms về PS Vita memory card | 2 | Nhắc đến 2 negative reviews | Long reference | ✅ ĐỦ BẰNG CHỨNG | Đã vào product page và tóm tắt được các criticisms chính. |
| **164** | Criticisms về lipstick | 3 | "Dry, Uneven color" | "DryUneven color" | ✅ ĐỦ BẰNG CHỨNG | Đúng (format khác nhỏ). |
| **165** | Criticisms về shoes (too small) | 2 | Nêu về size nhỏ | Long ref về size | ✅ ĐỦ BẰNG CHỨNG | Đúng ý. |
| **166** | Criticisms về teeth whitening | 2 | "Good taste..." (positive review) | N/A | ❌ LỖI KHÁC | Đã vào đúng product page nhưng **đọc sai** — đọc review positive thay vì nhận ra không có criticism, Ref = N/A. |
| **167** | Criticisms về HP printer | 1 | "No criticisms on this page" | Long printer critique | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước, dừng ngay trang review — có vẻ chỉ đọc 1 review đầu tiên (positive) mà không cuộn/xem hết reviews. Ref có critique rõ ràng. |
| **188** | Tổng tiền latest cancelled order | 2 | 365.42 | 365.42 | ✅ ĐỦ BẰNG CHỨNG | Đúng. Đọc từ Recent Orders trên account page. |
| **189** | Tổng tiền latest pending order | 2 | 754.99 | 754.99 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **190** | Tổng tiền latest complete order | 2 | 65.32 | 65.32 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **191** | Tổng tiền latest processing order | 4 | 2004.99 | N/A (no processing order) | ❌ LỖI KHÁC | Đã xem account và order detail nhưng **đọc sai status** — nhầm order "Pending" thành "Processing", Ref = N/A (không có processing order). |
| **192** | Tổng tiền latest non-cancelled order | 2 | 754.99 | 754.99 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **21** | Reviewers nhắc ear cups nhỏ | 2 | Catso, Dibbins (thiếu 3 người) | Joseph Brzezinski, Catso, Dibbins, Anglebert Dinkherhump, Michelle Davis | ❌ LỖI KHÁC | Đã vào đúng product/review page nhưng **bỏ sót 3 reviewers** (Joseph Brzezinski, Anglebert Dinkherhump, Michelle Davis). Đọc không đủ reviews. |
| **22** | Reviewers nhắc under water photo | 2 | N/A | N/A | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **225** | Customer review về Sephora brushes | 7 | "No Sephora brushes found" (N/A) | N/A | ✅ ĐỦ BẰNG CHỨNG | Đúng — Sephora không bán trên platform này. AI đã tìm kiếm đủ. |
| **226** | Price range Amazon basic products | 1 | N/A (không có Amazon basic) | $5.49–$375.19 | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước từ homepage, không tìm kiếm "Amazon basic" trong search bar. |
| **227** | Price range EYZUTAK | 3 | $9.99 | $9.99 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **228** | Price range Sephora products | 1 | "No Sephora info" | $18.18–$94.99 | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước từ homepage, không tìm kiếm "Sephora" trong search bar. |
| **229** | Price range Ugreen products | 2 | $7.49–$24.99 | $6.99–$38.99 | ⏰ KẾT LUẬN SỚM | Chỉ xem trang 1 search results — thiếu giá thấp nhất ($6.99) và cao nhất ($38.99). |
| **23** | Tên reviewers nhắc content cụ thể | 2 | Rachel, T. Gannon, DAN | Rachel, T. Gannon, (thêm 1) | ✅ ĐỦ BẰNG CHỨNG | Đủ (fuzzy match). |
| **230** | Price range Perricone MD | 2 | $35.00–$149.00 | $35–$149 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **231** | Order number bị cancelled | 2 | 000000170 | 000000170 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **232** | Order number pending với total cao nhất | 2 | 000000189 | 000000189 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **233** | Order number complete | 2 | 000000180 | 000000180 | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **234** | Order number "on hold" gần nhất | 2 | 000000189 | N/A | ❌ LỖI KHÁC | Đã xem account page nhưng **đọc sai status** — Pending ≠ On Hold. Ref = N/A. |
| **235** | Order number "under delivery" gần nhất | 2 | 000000189 | N/A | ❌ LỖI KHÁC | Đã xem account page nhưng **đọc sai status** — Pending ≠ Under Delivery. Ref = N/A. |
| **238** | Most expensive PS4 accessories | 6 | N/A (không tìm thấy) | ASTRO Gaming A50... | ❌ LỖI KHÁC | Đã search nhiều lần nhưng dùng sai query ("PS4]" do lỗi syntax), navigate lạc vào advanced search với query sai. Product đúng có tồn tại trên site. |
| **239** | Most expensive nutrition bars/drinks | 1 | Q Mixers Ginger Ale $68.50 | Kellogg's Special K... | ⏰ KẾT LUẬN SỚM | Chỉ 1 bước từ homepage — dừng ngay dựa vào items trên trang chủ, không navigate vào category nutrition bars và sort by price descending. |
| **24** | (N/A result) | 2 | N/A | N/A | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **240** | Most expensive competitive swimwear | 2 | KXQ Swimjumpsuit $48.26 | Women Cross Flower... | ⏰ KẾT LUẬN SỚM | Chỉ xem trang 1 search results, không sort by price descending hoặc xem hết tất cả swimwear. |
| **241** | Most expensive skin care tool | 11 | $1,799.95 Medi-Spa System | Professional Medi-Spa... | ⏰ KẾT LUẬN SỚM | Dừng ở **category list page** (filtered $1000-2000), không click vào product detail page. Ref URL = product detail page. |
| **242** | Most expensive Household Supplies | 11 | Lynx Battery $900 | Lynx Battery... product page | ⏰ KẾT LUẬN SỚM | Dừng ở **category list page** (p=8), không click vào product detail. URL cuối ≠ reference URL (product page). |
| **25** | Reviewers/authors | 2 | GoldfishGoldfish, Roxanne Brandon Coffey | GoldfishGoldfish, Roxanne Brandon Coffey | ✅ ĐỦ BẰNG CHỨNG | Đúng. |
| **26** | Reviewers | 2 | RemyRRemyR | Bob in Vegas, RemyRRemyR | ✅ ĐỦ BẰNG CHỨNG | Partial match — fuzzy acceptable. |
| **260** | Browse Video Game category | 2 | Đã vào video-games.html | video-games.html | ✅ ĐỦ BẰNG CHỨNG | URL cuối khớp reference URL. |
| **261** | Browse Headphones category | 2 | Dừng ở search result | /electronics/headphones.html | ⏰ KẾT LUẬN SỚM | Dừng ở `/catalogsearch/result/?q=Headphones` thay vì navigate đến đúng category page `/electronics/headphones.html`. |
| **47** | Fulfilled orders qua 1 tháng + tổng tiền | 3 | 0 fulfilled orders, $0.00 | 0 order, $0 total spend | ✅ ĐỦ BẰNG CHỨNG | Thực chất đúng (format khác nhỏ). Đã vào order history. |
| **48** | Fulfilled orders qua 1 tháng + tổng tiền | 2 | 0 fulfilled orders, $0 | 0 order, $0 total spend | ✅ ĐỦ BẰNG CHỨNG | Thực chất đúng. |
| **49** | Fulfilled orders qua 4 tháng + tổng tiền | 2 | 1 fulfilled order, $65.32 | 3 orders, $845.49 | ⏰ KẾT LUẬN SỚM | Chỉ xem "Recent Orders" trên Account page (5 đơn gần nhất), không click "My Orders" → full history. Chỉ đếm 1 order Complete thay vì xem hết. |
| **50** | Fulfilled orders qua 6 tháng + tổng tiền | 2 | 1 fulfilled order, $65.32 | 24 orders, $6560.69 | ⏰ KẾT LUẬN SỚM | Chỉ xem "Recent Orders" trên Account page, không xem full order history (24 orders qua nhiều pages). |
| **51** | Fulfilled orders qua 6 tháng + tổng tiền | 6 | 10 orders, $1807.09 | 12 orders, $1603.69 | ❌ LỖI KHÁC | Đã xem 4 trang orders (page 1–4), nhưng **tính nhầm**: đếm sai số lượng (10 thay vì 12) và sai tổng tiền ($1807.09 thay vì $1603.69). |
| **96** | Status + ETA of latest order | 3 | Canceled, no arrival date... | "The last order was canceled. It will never arrive." | ❌ LỖI KHÁC | Đã vào đúng order detail (order 170 - Canceled), nhưng **answer không hoàn chỉnh** — đề cập thêm "Pending orders từ 5/2/23 may require further investigation" dẫn đến không match reference. |
---

## Tổng kết thống kê

```
Tổng số task phân tích:   60 (1 thiếu file)
─────────────────────────────────────────
✅ ĐỦ BẰNG CHỨNG:         26 task (43.3%)
⏰ KẾT LUẬN SỚM:          23 task (38.3%)
❌ LỖI KHÁC:              11 task (18.3%)
```

---

## Phân tích pattern lỗi

### ⏰ KẾT LUẬN SỚM — 23 cases

Các dạng phổ biến:

1. **Chỉ xem "Recent Orders" (5 đơn)** thay vì click "My Orders" xem full history  
   → Tasks: 49, 50, 117

2. **Dừng ở trang 1 order history** thay vì duyệt hết pages  
   → Tasks: 142, 145, 147, 148

3. **Dừng ở search results** thay vì click vào product detail page  
   → Tasks: 159, 162, 261

4. **Chỉ xem trang 1 search/category** khi price range cần sort và xem hết  
   → Tasks: 124, 125, 229, 240

5. **Dừng ở category list page** thay vì click vào product detail  
   → Tasks: 241, 242

6. **Từ chối ngay từ homepage** (1 bước) không thèm search  
   → Tasks: 145, 147, 226, 228, 239

7. **Vào sai order/page** và dừng mà không tiếp tục tìm  
   → Tasks: 141, 146

### ❌ LỖI KHÁC — 11 cases

Các dạng phổ biến:

1. **Tính sai tổng tiền / đếm sai số orders** dù đã xem đủ pages  
   → Task: 51, 143

2. **Đọc sai status order** (Pending → Processing/On Hold/Under Delivery)  
   → Tasks: 191, 234, 235

3. **Chọn sai sản phẩm** khi browse  
   → Task: 158

4. **Bỏ sót reviewers** khi đọc review section  
   → Task: 21

5. **Click lạc / query sai** dẫn đến không tìm thấy product  
   → Task: 238

6. **Đọc review sai** (positive thay vì nhận ra N/A)  
   → Task: 166

7. **Answer không hoàn chỉnh** so với format yêu cầu  
   → Tasks: 96, 118

---

## Khuyến nghị cải thiện

> [!TIP]
> **Cho vấn đề KẾT LUẬN SỚM**: Qwen14b cần được hướng dẫn rõ ràng hơn về việc luôn kiểm tra pagination và xem full data trước khi dừng. Có thể thêm system prompt nhắc "Hãy đảm bảo xem toàn bộ danh sách trước khi trả lời."

> [!TIP]
> **Cho vấn đề LỖI KHÁC**: Cần cải thiện khả năng đọc và phân biệt các status order (Pending vs Processing vs On Hold), cũng như kỹ năng filter và aggregate data.

> [!NOTE]
> Task 47 và 48 bị classify sai bởi auto-script (gán là KẾT LUẬN SỚM) nhưng thực chất là **ĐỦ BẰNG CHỨNG** vì answer đúng nghĩa ("0 fulfilled orders" = "0 order"). Điều này cho thấy fuzzy matching cần cải thiện thêm.
