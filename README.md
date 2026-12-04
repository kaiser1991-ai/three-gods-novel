# Three Gods & The God's Heart — SS2 Reader & AI Co-Writer

Ứng dụng web một file (`index.html`) để đọc và đồng sáng tác **Three Gods & The God's Heart — SS2** trong giao diện tối, điện ảnh. Chạy trực tiếp trên PC và iPhone 7 Plus (Safari iOS 15), không cần build, không cần framework.

## Tính năng

- **Trình đọc điện ảnh**: nền `#090D16`, khung đọc sang trọng, cỡ chữ 16–22px, giãn dòng, Serif/Sans.
- **Nhấn mạnh thẻ cảnh**: `[CINEMA – MỞ ĐẦU]`, `[CHUYỂN CẢNH]`, `[CINEMA – KẾT THÚC CHƯƠNG]` được render thành dải vàng có nhịp phim.
- **Nhạc nền 8 bài** trong `./file_mp3/`: chọn bài, phát/tạm dừng, bài kế, lặp, ngẫu nhiên, âm lượng 0–100%.
- **Tủ chương cá nhân**: lưu bằng `localStorage`, tự lưu khi gõ, xuất `.txt` / `.json`, nhập `.json`.
- **Firebase PIN Sync**: sao lưu/khôi phục tủ chương qua Firestore bằng PIN, mặc định `Baodang1706`.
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
2. Mở **AI Studio** trong app (biểu tượng lấp lánh), dán key, nhấn **Lưu**.
3. Key chỉ lưu trong `localStorage` của trình duyệt và **không** được đưa vào file xuất `.json` hay bản sao Firebase.

Chuỗi model dự phòng:

```text
gemini-3.5-flash-lite → gemini-2.5-flash → gemini-3-flash-preview
```

- `maxOutputTokens: 4096`; nếu model dừng vì hết token hoặc câu bị cắt, app tự gọi phần tiếp nối và ghép lại.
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

## Firebase PIN Sync

Ứng dụng dùng Firestore REST API, không cần SDK hay cấu hình build.

### Thiết lập

1. Tạo project tại [Firebase Console](https://console.firebase.google.com/).
2. **Build → Firestore Database → Create database**, chọn chế độ test để bắt đầu.
3. **Project settings → Your apps → Web app**, copy `projectId` và `apiKey`.
4. Trong app, mở **Firebase PIN Sync**, dán Project ID + Web API Key, giữ PIN `Baodang1706` hoặc đổi PIN riêng, rồi nhấn **Đẩy lên đám mây**.

### Rules mẫu

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /novels/three-gods-ss2 {
      allow read, write: if true;
    }
    match /novels/three-gods-ss2/parts/{partId} {
      allow read, write: if true;
    }
  }
}
```

**Cảnh báo bảo mật:** PIN chỉ là lớp bảo vệ trong ứng dụng, không phải mã hoá. Với rules mở, ai biết Project ID và API key đều có thể đọc/ghi dữ liệu. Chỉ dùng cho project cá nhân, không lưu thông tin nhạy cảm, và tắt/xoá project khi không cần.

### Cách lưu

- Mỗi 10 chương được ghi thành một document trong `novels/three-gods-ss2/parts/ss2_<version>_<index>`.
- Document meta `novels/three-gods-ss2` được ghi **sau cùng**, chứa PIN, version, số phần, số chương, trí nhớ và Story Bible.
- Khi kéo bản lưu, app đọc meta, kiểm tra PIN, tải song song các phần rồi ghép lại.
- Cách chia phần tránh giới hạn 1 MiB mỗi document của Firestore khi tủ truyện dài tới 100 chương.

## Dữ liệu và sao lưu

Các khoá `localStorage`:

| Khoá | Nội dung |
| --- | --- |
| `tgss2.settings.v1` | API key, cỡ chữ, font, nhạc, Firebase, Story Bible |
| `tgss2.chapters.v1` | Danh sách chương |
| `tgss2.memory.v1` | Tóm tắt cốt truyện |
| `tgss2.ui.v1` | Chương đang đọc, vị trí cuộn |

- `localStorage` có giới hạn dung lượng (thường 5–10 MB mỗi origin). Với truyện dài, hãy xuất `.json` định kỳ.
- File `.json` chứa chương, trí nhớ, Story Bible và tuỳ chọn đọc; **không** chứa Gemini API key, Firebase API key hay PIN.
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
| Gemini báo 429 | Hết quota/rate limit; đợi hoặc dùng key/project khác. |
| Firestore 403 | Rules chưa cho phép đọc/ghi `novels/three-gods-ss2` và thư mục con `parts`. |
| Firestore 404 | Sai Project ID hoặc chưa bật Firestore Database. |
| PIN không đúng | PIN trên thiết bị phải trùng PIN đã dùng khi đẩy bản lưu. |
| Mất dữ liệu sau khi xoá cache | Khôi phục từ Firebase hoặc file `.json` đã xuất. |

## Ghi chú kỹ thuật

- Một file HTML/CSS/JS thuần, không dependency runtime.
- Âm thanh đi qua Web Audio `GainNode` sau thao tác đầu tiên để âm lượng hoạt động trên Safari; có fallback `audio.volume`.
- Ô nhập trên mobile dùng `font-size: 16px` để tránh Safari tự zoom.
- Chiều cao app dùng biến `--vh` cập nhật theo kích thước viewport, tôn trọng `safe-area-inset`.
- Chuyển động dùng `transform`/`opacity`; tôn trọng `prefers-reduced-motion`.
- Không dùng `:has()`, `dvh` hay lookbehind regex để tương thích iOS 15.

## Giấy phép

Dự án cá nhân cho truyện **Three Gods & The God's Heart — SS2**. Nhạc trong `file_mp3/` thuộc về chủ sở hữu tương ứng; chỉ dùng khi bạn có quyền.
