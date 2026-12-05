# Chưởng Mực

Game đối kháng hai người chơi trên trình duyệt. Mỗi người tự vẽ chưởng và nét né trên màn hình của mình, không ai thấy người kia vẽ gì cho tới khi đồng hồ về 0.

Chơi tại: https://phungrk.github.io/kameyoko/

## Cách chơi

1. Một người bấm **Tạo phòng**, rồi bấm **Chép link mời** và gửi link cho người kia (hoặc đọc mã phòng 4 ký tự).
2. Người kia mở link, nhập tên, bấm **Vào phòng**.
3. Chủ phòng chọn thời gian vẽ (3, 5 hoặc 10 giây) và bắt đầu loạt 10 trận.
4. Chưa có ai chơi cùng thì bấm **Luyện tập với máy**.

## Luật tóm tắt

- **Năm hành:** hình vẽ quyết định hành. Kim dẹt ngang, Mộc dựng đứng, Thủy vòng rỗng, Hỏa từ 4 nét rời, Thổ khối tô đặc.
- **Khắc ×2:** Kim → Mộc → Thổ → Thủy → Hỏa → Kim. **Sinh ×1,3:** Mộc → Hỏa → Thổ → Kim → Thủy → Mộc.
- **Ba tầng:** khung vẽ chia Thượng, Trung, Hạ. Lực mỗi tầng bằng lượng mực vẽ trong tầng đó. Từng tầng đấu riêng, phần lực dư trừ máu đối thủ.
- **Thể lực:** mỗi hiệp có 3,5 thể lực dùng chung cho chưởng và né.
- **Né:** lượt 2 kéo một nét. Lên là nhảy, xuống là cúi, kéo càng dài né càng nhiều tầng (mỗi tầng khoảng 1 thể lực). Kéo ngang là lách tầng Trung.
- **Loạt 10 trận:** mỗi trận 100 máu, tối đa 12 hiệp. Cả loạt chỉ có 80 mực, không hồi. Dốc bình một lần mỗi trận: lực ×2, mực ×2.

## Kết nối hoạt động thế nào

Trang là web tĩnh, không có máy chủ riêng. Hai trình duyệt nối trực tiếp với nhau bằng WebRTC qua thư viện [PeerJS](https://peerjs.com) (bản 1.5.4, đặt sẵn trong repo). Máy chủ công cộng của PeerJS chỉ dùng để hai máy tìm thấy nhau lúc đầu; dữ liệu trận đấu đi thẳng giữa hai máy.

Giới hạn cần biết:

- Chủ phòng phải giữ trang mở. Chủ phòng đóng trang là phòng mất.
- Một số mạng công ty hoặc mạng di động chặn kết nối trực tiếp. Khi đó người chơi sẽ thấy thông báo không nối được và cần đổi mạng.
- Máy chủ ghép nối là dịch vụ miễn phí của PeerJS, không có cam kết về độ ổn định.
- Game tin vào máy của người chơi, nên không chống được gian lận có chủ đích.

## Cấu trúc

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ game: giao diện, luật, hoạt cảnh, kết nối |
| `peerjs.min.js` | Thư viện PeerJS 1.5.4 (giấy phép MIT, xem `LICENSE-peerjs.txt`) |
| `.nojekyll` | Báo GitHub Pages phục vụ file nguyên trạng |

Muốn dùng máy chủ ghép nối riêng, đặt `window.CM_PEER_OPTS = { host, port, path, secure }` trước khi nạp game.
