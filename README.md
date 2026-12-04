# Three Gods & The God's Heart — SS2 Reader & AI Co-Writer

Ứng dụng web một file (`index.html`) để đọc và đồng sáng tác **Three Gods & The God's Heart — SS2** trong giao diện tối, điện ảnh. Chạy trực tiếp trên PC và iPhone 7 Plus (Safari iOS 15), không cần build, không cần framework.

## Tính năng

- **Trình đọc điện ảnh**: nền `#090D16`, khung đọc sang trọng, cỡ chữ 16–22px, giãn dòng, Serif/Sans.
- **Nhấn mạnh thẻ cảnh**: `[CINEMA – MỞ ĐẦU]`, `[CHUYỂN CẢNH]`, `[CINEMA – KẾT THÚC CHƯƠNG]` được render thành dải vàng có nhịp phim.
- **Nhạc nền 8 bài** trong `./file_mp3/`: chọn bài, phát/tạm dừng, bài kế, lặp, ngẫu nhiên, âm lượng 0–100%.
- **Tủ chương cá nhân**: lưu bằng `localStorage`, tự lưu khi gõ, xuất `.txt` / `.json`, nhập `.json`.
- **Đồng bộ PC ↔ iPhone bằng ID**: ô ID duy nhất (mặc định `Baodang1706`) nằm ngay trong AI Studio, kèm hai nút **⬆️ Lưu lên mây** / **⬇️ Tải về máy**; app tự đồng bộ khi mở trang và sau mỗi chương mới qua Firebase Realtime Database REST.
- **Gemini AI co-writer**: dùng API key của bạn, viết tiếp 1.500–2.500 từ tiếng Việt, có Story Bible và trí nhớ cốt truyện.
- **Bảng đạo diễn**: nhập chỉ đạo tình tiết, chọn gợi ý nhanh, viết tiếp chương mới hoặc viết lại chương hiện tại.
- **Trí nhớ tự động**: sau mỗi chương mới, app lưu tóm tắt 4–5 dòng và đưa vào ngữ cảnh các chương sau.

## Cấu trúc

```text
three-gods-novel/
├─ index.html          # Toàn bộ ứng dụng
├─ README.md
└─ file_mp3/
   ├─ MONTAGEM CARBONICA (Slowed).mp3
   ├─ MONTAGEM GLORIA.mp3
   ├─ judas-phonk.mp3
   ├─ tap-yeu-di.mp3
   ├─ mashup-khong-dau-nua-roi.mp3
   ├─ trang-non.mp3
   ├─ thanh-do.mp3
   └─ lac-troi.mp3
```

Không đổi tên file MP3 và không đổi vị trí thư mục. App tự mã hoá khoảng trắng trong đường dẫn để Safari iOS 15 phát được.

## Chạy trên máy

Không mở trực tiếp bằng `file://` vì Safari/Chrome có thể chặn audio và một số thao tác. Hãy chạy một web server tĩnh tại thư mục dự án:

```bash
# Python 3
python -m http.server 8000
```

Mở `http://localhost:8000`.

### iPhone 7 Plus trong cùng Wi-Fi

1. Chạy server với cổng mở trên mạng LAN (ví dụ `python -m http.server 8000`).
2. Lấy IP LAN của máy tính (ví dụ `192.168.1.20`).
3. Trên iPhone, mở `http://192.168.1.20:8000` bằng Safari.
4. Nếu không vào được, kiểm tra Windows Firewall đang cho phép Python/port `8000`.

Khi deploy lên Vercel, chỉ cần mở URL HTTPS trên iPhone. Có thể **Add to Home Screen** để dùng như app.

## Gemini AI

1. Vào [Google AI Studio](https://aistudio.google.com/apikey) và tạo API key.
2. Mở **AI Studio** trong app (biểu tượng lấp lánh), dán key vào ô `AIza...` rồi nhấn **💾 Lưu Key**. Khi đã lưu, chip trạng thái chuyển xanh **✅ Đã lưu** và key vẫn còn sau khi tải lại trang.
3. Key chỉ lưu trong `localStorage` của trình duyệt và **không** được đưa vào file xuất `.json` hay bản sao đồng bộ đám mây.

Chuỗi model dự phòng:

```text
gemini-3.5-flash-lite → gemini-3.6-flash → gemini-2.5-flash → gemini-2.5-flash-lite → gemini-3-flash-preview
```

- **Tự chuyển làn khi quá tải**: gặp `503`, `429` hoặc thông báo `high demand` / `overloaded`, app thử lại đúng model đó thêm tối đa 2 lần (nghỉ 1,2 giây), rồi tự nhảy sang model kế tiếp trong chuỗi — tổng tối đa 15 lượt gọi trước khi báo máy chủ quá tải. Trong lúc chuyển làn, nút viết chương và overlay hiển thị `⏳ Đang chuyển máy chủ dự phòng...` / `⏳ Máy chủ quá tải · thử lại ...`.
- `maxOutputTokens: 8192` cho chương mới; nếu model dừng vì hết token hoặc câu bị cắt, app tự gọi phần tiếp nối và ghép lại.
- Mỗi chương yêu cầu 1.500–2.500 từ, viết liền mạch sau Chương 24.
- Story Bible SS2 được gửi làm `systemInstruction`: 4 thế lực hậu chiến, 3 vị Thần, quy tắc xưng hô, bí mật chưa được lộ.
- Khi generate, nội dung chương và Story Bible được gửi tới Google Gemini. Không đưa thông tin nhạy cảm vào truyện nếu bạn không muốn.

### Trí nhớ cốt truyện

- Ngay sau khi tạo chương, app lưu một bản tóm tắt cục bộ (trạng thái “đang tinh chỉnh”).
- Sau đó Gemini tạo bản tóm tắt 4–5 dòng và thay thế bản cục bộ.
- Ngữ cảnh chương mới gồm: nền cốt truyện chương 1–24 + tối đa 11 tóm tắt gần nhất.
- Có thể xoá trí nhớ trong AI Studio, nhưng nên giữ để truyện không mâu thuẫn.

### Quy tắc xưng hô đã cài sẵn

- Hạ Nhi luôn xưng `em`, gọi Bảo là **anh Bảo**; người khác gọi cô là `em`, dùng `anh/chị`, tuyệt đối không dùng `tớ`.
- Nhóm đồng lứa dùng `tớ/cậu`.
- Đức xưng `em`, gọi Bảo là **Đại ca**.
- Linh gắn với ký ức cây cổ thụ / Linh Châu.
- Giữ kín quá khứ của Bảo, kế hoạch rút lui của Hắc Hội và vết nứt Trái Tim Thần cho đến khi truyện mở dần.

Có thể sửa toàn bộ trong **⚙️ Sửa Story Bible**. Nút **Khôi phục mặc định** đưa về bản gốc.

## Đồng bộ PC ↔ Mobile bằng ID

Ứng dụng dùng Firebase Realtime Database REST API, không cần SDK, không cần Project ID, Web API Key hay OAuth2. Chỉ cần **Mã ID liên kết** trùng nhau trên mọi thiết bị.

- Database dùng chung: `spy-sync-default-rtdb.asia-southeast1.firebasedatabase.app`
- Nhánh dữ liệu: `/three-gods-novel/<Mã ID>.json`
- Mã ID chỉ giữ chữ, số, `-`, `_`; tối thiểu 4 và tối đa 32 ký tự. Mặc định `Baodang1706`.
- Lưu bằng `PUT`, tải bằng `GET` có cache-bust để luôn nhận bản mới nhất.
- Không gửi Gemini API Key, Firebase Web API Key hay PIN lên đám mây.

### Cách dùng

1. Mở **AI Studio** (biểu tượng lấp lánh). Ô **Đồng bộ PC ↔ iPhone** và hai nút nằm ngay trong bảng, không có cửa sổ phụ.
2. Nhập **Mã ID** giống nhau trên PC và iPhone (mặc định `Baodang1706`).
3. Lần đầu, trên thiết bị có dữ liệu đầy đủ, nhấn **⬆️ Lưu lên mây**.
4. Từ đó app **tự đồng bộ mỗi khi mở trang**: bản nào mới hơn (theo thời điểm cập nhật) sẽ thắng và được áp dụng/đẩy lên mà không hỏi lại. Sau khi AI viết xong chương mới, app cũng tự đẩy bản lưu.
5. Cần thao tác thủ công thì dùng **⬆️ Lưu lên mây** hoặc **⬇️ Tải về máy** (tải về có xác nhận thay thế).

### Dữ liệu được đồng bộ

- Toàn bộ tủ chương: tiêu đề, nội dung, thứ tự, chương hồi tưởng.
- Story Memory (tóm tắt cốt truyện).
- Story Bible.
- Cài đặt đọc: cỡ chữ, giãn dòng, font.
- Không gồm: Gemini API Key, âm lượng/nhạc và trạng thái UI cục bộ.

### Lưu ý bảo mật

Mã ID là khoá dữ liệu, **không phải mã hoá**. Database dùng chung và rules đang mở; ai biết ID đều có thể đọc/ghi nhánh đó. Chỉ dùng cho truyện cá nhân, giữ kín ID, không lưu thông tin nhạy cảm và xuất `.json` định kỳ để có bản sao độc lập. Nếu cần riêng tư hơn, tạo Firebase Realtime Database của riêng bạn rồi đổi `RTDB_BASE` trong `index.html`.

## Dữ liệu và sao lưu

Các khoá `localStorage`:

| Khoá | Nội dung |
| --- | --- |
| `tgss2.settings.v1` | API key, cỡ chữ, font, nhạc, Mã ID đồng bộ, Story Bible |
| `tgss2.chapters.v1` | Danh sách chương |
| `tgss2.memory.v1` | Tóm tắt cốt truyện |
| `tgss2.ui.v1` | Chương đang đọc, vị trí cuộn |

- `localStorage` có giới hạn dung lượng (thường 5–10 MB mỗi origin). Với truyện dài, hãy xuất `.json` định kỳ.
- File `.json` chứa chương, trí nhớ, Story Bible và tuỳ chọn đọc; **không** chứa Gemini API key hay Mã ID đồng bộ.
- **Cài đặt → Xoá dữ liệu** đưa tủ truyện về Chương 24 và xoá trí nhớ; không thể hoàn tác.

## Điều khiển

- `Esc`: đóng modal/drawer.
- `←` / `→`: chương trước/sau khi không gõ trong ô nhập.
- Vuốt ngang trên vùng đọc (mobile) để chuyển chương.
- Trên iPhone, âm lượng dùng nút cứng của máy; thanh âm lượng trong app dành cho desktop.

## Deploy lên Vercel

### Cách 1 — GitHub + Vercel

1. Đẩy repo lên GitHub (xem bên dưới).
2. Vercel → **Add New → Project** → chọn repo.
3. Framework Preset: **Other**; Build Command để trống; Output Directory: `.`.
4. Deploy. Vercel phục vụ `index.html` và thư mục `file_mp3` như tài nguyên tĩnh.

### Cách 2 — Vercel CLI

```bash
npm i -g vercel
vercel
vercel --prod
```

Khi được hỏi, chọn project hiện tại và giữ cấu hình tĩnh mặc định.

## Đẩy lên GitHub

```bash
git init
git add index.html README.md file_mp3
git commit -m "feat: Three Gods SS2 reader and AI co-writer"
git branch -M main
git remote add origin https://github.com/kaiser1991-ai/three-gods-novel.git
git push -u origin main
```

Repo đích: `kaiser1991-ai/three-gods-novel`.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
| --- | --- |
| Bấm phát nhưng không có tiếng | Chạm trực tiếp nút ▶ một lần (Safari chặn autoplay); kiểm tra file trong `file_mp3/` đúng tên. |
| Âm lượng không đổi trên iPhone | Dùng nút âm lượng của iPhone; Safari không cho chỉnh âm lượng phần tử audio bằng JS. |
| Gemini báo 400/403 | Key sai, bị hạn chế hoặc chưa bật Gemini API cho project. Tạo key mới tại AI Studio. |
| Gemini báo 429 | Hết quota/rate limit; app đã tự thử lại 2 lần mỗi model rồi chuyển model khác. Nếu vẫn lỗi, đợi vài phút hoặc dùng key/project khác. |
| Gemini báo 503 / high demand | Máy chủ Google quá tải giờ cao điểm; app tự thử lại và chuyển qua cả 5 model dự phòng (tối đa 15 lượt). Chờ 30–60 giây rồi bấm viết lại — bản thảo hiện tại không bị mất. |
| Đồng bộ báo 401/403 | Rules Realtime Database đang chặn nhánh `three-gods-novel`; kiểm tra quyền đọc/ghi. |
| Đồng bộ báo 404 | Sai URL database hoặc database đã bị xoá; kiểm tra `RTDB_BASE` trong `index.html`. |
| “Chưa có dữ liệu cho ID này” | ID chưa từng được lưu; nhấn **⬆️ Lưu lên đám mây** trên thiết bị có dữ liệu trước. |
| Mã ID không hợp lệ | Chỉ dùng chữ, số, `-`, `_`; tối thiểu 4 ký tự. |
| Tải về làm mất bản đang có | Thao tác thay thế có xác nhận; xuất `.json` trước khi tải nếu cần giữ bản cũ. |
| Mất dữ liệu sau khi xoá cache | Khôi phục từ Firebase hoặc file `.json` đã xuất. |

## Ghi chú kỹ thuật

- Một file HTML/CSS/JS thuần, không dependency runtime.
- **Không dùng `backdrop-filter: blur`**: ngăn kéo AI Studio và thư viện dùng nền đặc `#0D1320`, chỉ trượt bằng `transform` nên mở tức thì và giữ 60fps trên iPhone 7 Plus (Safari iOS 15).
- Âm thanh đi qua Web Audio `GainNode` sau thao tác đầu tiên để âm lượng hoạt động trên Safari; có fallback `audio.volume`.
- Ô nhập trên mobile dùng `font-size: 16px` để tránh Safari tự zoom.
- Chiều cao app dùng biến `--vh` cập nhật theo kích thước viewport, tôn trọng `safe-area-inset`.
- Chuyển động dùng `transform`/`opacity`; tôn trọng `prefers-reduced-motion`.
- Không dùng `:has()`, `dvh` hay lookbehind regex để tương thích iOS 15.

## Giấy phép

Dự án cá nhân cho truyện **Three Gods & The God's Heart — SS2**. Nhạc trong `file_mp3/` thuộc về chủ sở hữu tương ứng; chỉ dùng khi bạn có quyền.
