# TikTok Live tương tác: hướng dẫn từng bước

App này kết nối vào phiên LIVE TikTok của bạn để đọc **bình luận, quà tặng, lượt thích, follow, share**. Sau đó app hiện các sự kiện đó lên một **overlay** (lớp hiệu ứng trong suốt) mà bạn chèn vào video live.

```
TikTok LIVE ──► server.js (Node.js) ──► Bảng điều khiển  (http://localhost:3000)
                                    └─► Overlay trên live (http://localhost:3000/overlay.html)
                                              ▲
                                 OBS / TikTok LIVE Studio chèn overlay vào video
```

Overlay gồm: khung bình luận, thông báo khi có quà hoặc follow (kèm âm thanh), tim bay khi có like, thanh mục tiêu like và bảng top người tặng quà.

---

## Bước 1: Cài Node.js

1. Vào https://nodejs.org, tải bản **LTS** rồi cài đặt (cứ bấm Next).
2. Mở **Terminal** (Mac) hoặc **Command Prompt / PowerShell** (Windows), gõ:
   ```bash
   node -v
   npm -v
   ```
   Nếu thấy số phiên bản (ví dụ `v22.x.x`) là cài thành công. Cần Node **20 trở lên** (bản cũ hơn sẽ báo lỗi `Invalid regular expression flags` khi chạy).

> Nên cài thêm **VS Code** (https://code.visualstudio.com) để mở và sửa code cho dễ.

---

## Bước 2: Tạo project

### Cách A: dùng project có sẵn (nhanh nhất)
1. Giải nén file `tiktok-live-app.zip` vào một thư mục, ví dụ `D:\tiktok-live-app`.
2. Mở Terminal tại thư mục đó:
   ```bash
   cd D:\tiktok-live-app
   npm install
   ```

### Cách B: tự tạo từ đầu (để hiểu cấu trúc)
```bash
mkdir tiktok-live-app
cd tiktok-live-app
npm init -y
npm install tiktok-live-connector express socket.io
mkdir public
```
Mở `package.json`, thêm 2 dòng sau:
```json
"type": "module",
"scripts": { "start": "node server.js" },
```
Sau đó tạo 3 file với nội dung y như trong project mẫu:

| File | Vai trò |
|---|---|
| `server.js` | Kết nối TikTok, xử lý sự kiện, gửi dữ liệu cho 2 trang web |
| `public/index.html` | Bảng điều khiển: nhập username, xem sự kiện, thống kê |
| `public/overlay.html` | Overlay nền trong suốt để chèn vào live |

Cấu trúc cuối cùng:
```
tiktok-live-app/
├── server.js
├── package.json
├── .env.example
└── public/
    ├── index.html
    └── overlay.html
```

---

## Bước 3: Chạy app

```bash
npm start
```
Terminal sẽ hiện:
```
 Bảng điều khiển: http://localhost:3000
 Overlay (OBS / LIVE Studio): http://localhost:3000/overlay.html
```
Mở trình duyệt, vào **http://localhost:3000**.

> Để tắt app: nhấn `Ctrl + C` trong Terminal.

---

## Bước 4: Chạy thử khi chưa live

1. Ở bảng điều khiển, bấm **Mở overlay để xem thử ↗**.
2. Quay lại bảng điều khiển, bấm các nút ở mục **4. Thử nghiệm**: 💬 Bình luận, 🎁 Quà, ❤️ Like, ➕ Follow.
3. Xem overlay: bình luận chạy lên, quà hiện thông báo, tim bay...

Bước này giúp bạn chỉnh bố cục trước khi live thật.

---

## Bước 5: Chèn overlay vào video live

TikTok chỉ cho phát live từ máy tính theo một trong hai cách sau (tuỳ tài khoản có quyền gì):

### Cách 1: OBS Studio + Stream key
*Dùng được khi TikTok cấp **Server URL + Stream key** cho tài khoản của bạn.*

1. Cài OBS: https://obsproject.com
2. **Settings → Video**: đặt *Base* và *Output Resolution* = **1080x1920** (khung dọc).
3. Trong **Sources** bấm **+ → Browser** (Trình duyệt):
   - URL: `http://localhost:3000/overlay.html`
   - Width: `1080`, Height: `1920`
   - Kéo nguồn overlay lên **trên cùng** (trên camera/game).
4. **Settings → Stream**: Service = *Custom*, dán **Server URL** và **Stream key** lấy từ TikTok.
5. Bấm **Start Streaming**.

### Cách 2: TikTok LIVE Studio
1. Tải TikTok LIVE Studio từ trang chính thức của TikTok, rồi đăng nhập.
2. Thêm nguồn hiển thị overlay:
   - Nếu LIVE Studio có nguồn kiểu **Link / Browser / Web**: dán `http://localhost:3000/overlay.html`.
   - Nếu không có: mở overlay trong một cửa sổ Chrome riêng, rồi thêm nguồn **Window Capture** (chụp cửa sổ) và chọn cửa sổ đó.
3. Bắt đầu live.

### Tuỳ chỉnh overlay bằng URL
| URL | Tác dụng |
|---|---|
| `overlay.html?only=chat` | Chỉ hiện khung bình luận |
| `overlay.html?only=alert,goal` | Chỉ hiện thông báo quà/follow và thanh mục tiêu |
| `overlay.html?chat=10` | Hiện tối đa 10 bình luận |
| `overlay.html?sound=0` | Tắt âm thanh |
| `overlay.html?preview=1` | Xem thử trên trình duyệt: hiện viền khung dọc 9:16 trên nền tối (không dùng link này cho OBS) |

Overlay luôn giữ khung dọc **9:16** (thiết kế ở 1080x1920). Nếu cửa sổ hoặc nguồn Browser có tỉ lệ khác, khung sẽ tự co lại cho vừa và nằm giữa, phần thừa hai bên để trong suốt.

Bạn có thể thêm **nhiều nguồn Browser** với URL khác nhau, rồi đặt mỗi khối ở một vị trí trên màn hình.

---

## Bước 6: Kết nối vào phiên live thật

1. **Bắt đầu live trên TikTok trước.**
2. Ở bảng điều khiển, nhập username (ví dụ `@tenkenh`), rồi bấm **Kết nối**.
3. Chấm tròn chuyển **xanh lá** và hiện "Đang live" là đã kết nối thành công. Bình luận và quà sẽ hiện ngay.
4. Đặt **mục tiêu like** (ví dụ 5000) để người xem cùng thả tim cho đầy thanh.
5. Nếu bị rớt mạng, app tự kết nối lại sau 10 giây.

---

## Cấu hình thêm (không bắt buộc)

Copy `.env.example` thành `.env`, rồi sửa:
```
PORT=3000
TIKTOK_USERNAME=tenkenh      # tự kết nối khi chạy app
LIKE_GOAL=5000               # mục tiêu like mặc định
EULER_API_KEY=               # điền nếu hay bị lỗi giới hạn kết nối
```

---

## Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `'node' is not recognized` | Chưa cài Node.js, hoặc phải mở lại Terminal sau khi cài |
| `EADDRINUSE: port 3000` | App đang chạy ở cửa sổ khác. Tắt cửa sổ đó, hoặc đổi `PORT=3001` trong `.env` |
| "chưa phát live" / "Không tìm thấy phiên live" | Kiểm tra username, đảm bảo đã **bật live trước**, rồi chờ khoảng 30 giây và bấm Kết nối lại |
| "Bị giới hạn số lần kết nối" | Đợi vài phút, hoặc đăng ký key miễn phí tại https://www.eulerstream.com rồi điền vào `EULER_API_KEY` |
| Overlay trong OBS không hiện gì | Kiểm tra app còn đang chạy, URL đúng, nguồn Browser nằm trên cùng. Chuột phải vào nguồn → **Refresh** |
| Không nghe tiếng thông báo trong OBS | Trong nguồn Browser, tick **Control audio via OBS** |

---

## Lưu ý quan trọng

- Thư viện `tiktok-live-connector` là **thư viện không chính thức**: nó đọc dữ liệu công khai của phiên live, **không cần mật khẩu**. Khi TikTok thay đổi hệ thống, hãy cập nhật thư viện bằng lệnh `npm update tiktok-live-connector`.
- App chỉ **đọc** dữ liệu, không tự gửi bình luận hay thao tác trên tài khoản của bạn.
- Tuân thủ Nguyên tắc cộng đồng TikTok khi live (không ép buộc tặng quà, không nội dung lừa đảo).

## Ý tưởng mở rộng
- Đọc bình luận bằng giọng nói (Text-to-Speech).
- Mini game: người xem bình luận đáp án, hoặc tặng quà để "tấn công" boss.
- Lệnh trong chat như `!vote 1`, `!vote 2` để bình chọn.
- Lưu lịch sử quà vào file để cảm ơn người tặng sau buổi live.
