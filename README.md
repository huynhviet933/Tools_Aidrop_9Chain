HƯỚNG DẪN SỬ DỤNG TOOL NINECHAIN AUTO

1. CHUẨN BỊ & KHỞI CHẠY
- Cài đặt đủ các gói phụ thuộc: axios, colors, https-proxy-agent, chalk, node-machine-id Hoặc npm Install
- Khi khởi chạy lần đầu (hoặc chưa có License Key hợp lệ), tool hiển thị thông tin kênh/mua key và yêu cầu nhập License Key, sau đó lưu vào license.txt và xác thực HWID lên server.
- Tool chạy 1 luồng duy nhất Muốn đa luồng tùy chỉnh thì Mua bản vip riêng tại https://web.telegram.org/k/#@ToolAirDrop_Bot
- Chạy hết danh sách tài khoản sẽ tự đặt index.txt về 0 và chờ đến 07:00 AM để chạy vòng tiếp theo.
- Tài khoản lỗi thông tin đăng nhập (400, 401, 403) sẽ tự động bị xóa khỏi taikhoan.txt.

2. ĐỊNH DẠNG CÁC FILE ĐẦU VÀO
- taikhoan.txt:
  + Định dạng: email|password (mỗi tài khoản 1 dòng).
  + Ví dụ:
    user1@gmail.com|MatKhau123
    user2@gmail.com|MatKhau456
  + Lưu ý: Dòng sai định dạng thiếu dấu | hoặc thiếu email/password sẽ bị cảnh báo và bỏ qua.

- proxy.txt:
  + Định dạng: mỗi proxy 1 dòng (hỗ trợ http://ip:port hoặc http://user:pass@ip:port).
  + Ví dụ:
    http://127.0.0.1:8000
    http://user:pass@192.168.1.10:3128
  + Lưu ý: Phân bổ theo chỉ số idx % proxies.length. Nếu để trống sẽ chạy không proxy (No Proxy).

- user_agents.txt:
  + Định dạng: mỗi User-Agent 1 dòng.
  + Ví dụ:
    Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
  + Lưu ý: Nếu tài khoản đã có userAgent trong profiles.json thì ưu tiên dùng UA cũ; nếu thiếu sẽ dùng UA mặc định.

- license.txt:
  + Định dạng: 1 dòng chứa chuỗi License Key.
  + Ví dụ:
    XXXX-XXXX-XXXX-XXXX
  + Lưu ý: Tự tạo khi nhập key lần đầu. Nếu key không hợp lệ/hết hạn/sai HWID sẽ bị xóa trắng để nhập lại ở lần chạy sau.

3. CÁC FILE DỮ LIỆU ĐẦU RA (TỰ SINH / CẬP NHẬT)
- index.txt: Lưu vị trí dòng tài khoản hiện tại (0, 1, 2...) để chạy tiếp khi dừng/ngắt giữa chừng.
- profiles.json: Lưu thông tin phiên (accessToken, refreshToken, userAgent), điểm (currentPoint, totalPoint) và lastUpdate theo từng email.
- balance.txt: Lưu số dư theo định dạng: email | totalPoint | currentPoint.

Thông Tin Liên Hệ 

Free Airdrop Channel: https://t.me/Vietmmo_Aidrop 

Discord Channel: https://discord.com/invite/uw7dCDbnJu 

Purchase Keyline: https://web.telegram.org/k/#@ToolAirDrop_Bot

Donate : https://huynhviet933.github.io/donate_viet_mmo/
