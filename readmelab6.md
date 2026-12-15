# LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

Dự án thực hành **Bài Lab 6 – An toàn mạng và giám sát hệ thống** trên Windows 10/11 bằng **Python 3.12**, **Visual Studio Code** và **Npcap**. Chương trình bao gồm 6 bài thực hành từ xây dựng Web Server cơ bản, phân tích gói tin mạng (ARP, TCP, ICMP), quét cổng cho đến giám sát tài nguyên hệ thống và gửi cảnh báo qua Telegram Bot.

## 1. Nội dung thực hành

* **Phần 1 – Chuẩn bị môi trường & Python cơ bản (`hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py`):** Thiết lập môi trường ảo `.venv`, ôn tập cú pháp Python và kiểm tra thư viện cùng driver Npcap / card Loopback.
* **Bài 01 – Tạo Web Server (`webserver/`):** Xây dựng HTTP server 3 bậc (`webserver_b1.py`, `webserver.py`, `webserver-html.py`) phục vụ văn bản thuần và trang HTML, kiểm tra mã trạng thái HTTP `200`/`404` và xử lý lỗi thụt lề (`IndentationError`).
* **Bài 02 – Đối chiếu IP và MAC của Gateway (`netscanner/network_scanner.py`):** Sử dụng Scapy gửi gói tin ARP hỏi địa chỉ MAC của Default Gateway trên mạng riêng cục bộ và đối chiếu với bảng `arp -a`.
* **Bài 03 – Bắt gói TCP trên Loopback (`netcapture/network_capture.py`):** Lắng nghe lưu lượng TCP trên giao diện Loopback (`127.0.0.1`), phân tích quá trình bắt tay 3 bước với các cờ `S` (SYN), `SA` (SYN+ACK), `A` (ACK) và `PA` (PSH+ACK).
* **Bài 04 – Kiểm tra cổng trước và sau khi dừng server (`portscanner/port_scanner.py`):** Quét các cổng `[80, 443, 8080]` trên `127.0.0.1` để phân biệt trạng thái `OPEN`, `CLOSED (refused)` và `UNKNOWN`.
* **Bài 05 – Quan sát ping và chỉnh sửa bản sao ICMP (`icmp/`):** Bắt gói Echo Request (`Type=8`) và Echo Reply (`Type=0`) qua `icmp_listen.py`, sau đó chỉnh sửa payload bản sao ngoại tuyến (`LAB6_MODIFIED`) và tự động tính lại độ dài IP cùng checksum bằng `icmp_change.py`.
* **Bài 06 – Giám sát hệ thống và gửi thông báo (`monitor/`):** Thu thập thông số CPU, RAM, Disk, Network và tiến trình bằng `psutil`, ghi nhật ký 3 mẫu (`system_monitor.log`) và gửi bản tin định kỳ qua Telegram Bot (hoặc chạy nhánh ngoại tuyến `monitor-bot-offline.py`).
* **Phần 2 – Bài tập mở rộng (`mo_rong/port_gui.py`, `monitor/monitor-bot-disk.py`):** Giao diện đồ họa Tkinter quét cổng và bổ sung thông số dung lượng ổ đĩa (`Disk`) vào bản tin giám sát.

## 2. Yêu cầu hệ thống & Thư viện

* **Hệ điều hành:** Windows 10 / Windows 11.
* **Python:** Phiên bản 3.12 (khuyến nghị 3.12.10) kèm thư viện chuẩn `tkinter`.
* **Trình bắt gói tin:** [Npcap](https://npcap.com/#download) (bắt buộc cho Bài 02, Bài 03 và Bài 05).
* **Thư viện Python (`requirements.txt`):**
  * `scapy` — Xử lý giao thức ARP, TCP, ICMP và tệp `.pcap`.
  * `requests` — Tra cứu nhà sản xuất địa chỉ MAC (tùy chọn).
  * `psutil` — Thu thập chỉ số phần cứng và tiến trình hệ thống.
  * `python-telegram-bot` — Giao tiếp với Telegram Bot API.

## 3. Cấu trúc thư mục dự án

```text
Lab06/
├── requirements.txt                 # Danh sách thư viện phụ thuộc
├── hello.py                         # Chương trình nhập xuất cơ bản
├── python_co_ban.py                 # Thực hành biến, điều kiện, vòng lặp, hàm, dict, try/except
├── kiem_tra_moi_truong.py           # Kiểm tra Python, thư viện, Npcap và card Loopback
├── webserver/                       # Bài 01: Web Server 3 bậc
│   ├── webserver_b1.py              # Bậc 1: Trả chuỗi văn bản thuần
│   ├── webserver.py                 # Bậc 2: Phân nhánh đường dẫn (/, /admin, 404)
│   ├── webserver-html.py            # Bậc 3: Đọc và trả về tệp HTML
│   ├── index.html                   # Giao diện trang chủ
│   └── admin.html                   # Giao diện trang quản trị thử nghiệm
├── netscanner/                      # Bài 02: Quét ARP tìm MAC Gateway
│   └── network_scanner.py
├── netcapture/                      # Bài 03: Bắt gói TCP trên Loopback
│   └── network_capture.py
├── portscanner/                     # Bài 04: Quét cổng TCP cục bộ
│   └── port_scanner.py
├── icmp/                            # Bài 05: Bắt và sửa gói tin ICMP
│   ├── icmp_listen.py               # Bắt gói ping loopback và lưu icmp_original.pcap
│   └── icmp_change.py               # Sửa payload bản sao và lưu icmp_modified.pcap
├── monitor/                         # Bài 06: Giám sát hệ thống & Telegram Bot
│   ├── monitor_b1.py                # Đo nhanh CPU và RAM
│   ├── monitor.py                   # Ghi log 3 mẫu thông số ra system_monitor.log
│   ├── get_chat_id.py               # Lấy Chat ID từ Telegram Bot API
│   ├── send_test.py                 # Gửi tin nhắn kiểm thử tới Telegram
│   ├── monitor-bot.py               # Gửi 3 mẫu CPU/RAM định kỳ mỗi 60 giây qua Telegram
│   ├── monitor-bot-offline.py       # Chạy mô phỏng tạo bản tin ngoại tuyến
│   └── monitor-bot-disk.py          # Bản mở rộng gửi kèm thông số Disk
└── mo_rong/                         # Phần 2: Giao diện mở rộng
    └── port_gui.py                  # Ứng dụng Tkinter kiểm tra 3 cổng cục bộ
```

## 4. Hướng dẫn cài đặt và chạy chương trình

### Bước 1: Tạo môi trường ảo và cài thư viện
Mở thư mục `Lab06` bằng **Visual Studio Code**, mở **Terminal** và chạy các lệnh sau:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
```

### Bước 2: Chạy các bài thực hành
Mọi tệp kịch bản đều được thực thi trực tiếp qua trình thông dịch của môi trường ảo `.venv`:

```powershell
# Bài 01 - Chạy Web Server HTML (cổng mặc định 8080)
.\.venv\Scripts\python.exe .\webserver\webserver-html.py

# Bài 02 - Quét ARP xác thực MAC của Gateway
.\.venv\Scripts\python.exe .\netscanner\network_scanner.py

# Bài 03 - Bắt gói bắt tay TCP trên Loopback (giữ Web Server chạy ở Terminal khác)
.\.venv\Scripts\python.exe .\netcapture\network_capture.py

# Bài 04 - Kiểm tra trạng thái các cổng [80, 443, 8080]
.\.venv\Scripts\python.exe .\portscanner\port_scanner.py

# Bài 05 - Bắt gói ping cục bộ và chỉnh sửa bản sao ICMP
.\.venv\Scripts\python.exe .\icmp\icmp_listen.py
.\.venv\Scripts\python.exe .\icmp\icmp_change.py

# Bài 06 - Ghi log hệ thống và chạy Bot giám sát
.\.venv\Scripts\python.exe .\monitor\monitor.py
.\.venv\Scripts\python.exe .\monitor\monitor-bot.py
```

### Đổi cổng mặc định (nếu cổng 8080 đang bận)
Các kịch bản Web Server, bắt gói TCP và quét cổng đều hỗ trợ biến môi trường `LAB6_PORT`:

```powershell
$env:LAB6_PORT = "18080"
```

## 5. Lưu ý an toàn & Bảo mật

* Chỉ thực hành trên địa chỉ loopback `127.0.0.1` và mạng riêng do cá nhân quản lý (hotspot điện thoại / Wi-Fi gia đình).
* Không phát gói tin ICMP đã chỉnh sửa (`icmp_modified.pcap`) lên mạng.
* Không lưu cứng **Bot Token** hoặc **Chat ID** trong mã nguồn; chỉ nhập trực tiếp qua lời nhắc ẩn (`getpass`) khi chạy chương trình.