# 🗓️ Schedule Planner — Xếp Thời Khóa Biểu Đại Học

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1%2B-lightgrey.svg)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Webapp tự động tạo và tối ưu hóa **Thời Khóa Biểu không trùng lịch** cho sinh viên đại học từ dữ liệu HTML trích xuất từ Web Portal của trường. Giao diện thiết kế theo bố cục **Bento Box Grid** 2 cột liền mạch, hỗ trợ chuyển đổi **3 Theme** (*Sáng*, *Tối OLED*, *Pop Neubrutalism*) và chuẩn hóa tại [design-system/MASTER.md](design-system/MASTER.md).

---

## 🌟 Tính Năng Nổi Bật

- 🎨 **Giao diện Bento 3 Theme (Sáng / Tối / Pop)**: Chuyển đổi mượt mà giữa *Academic Light*, *OLED Dark* và *Neubrutalism Pop*, lưu trạng thái tự động trên trình duyệt.
- ⚡ **Lấy dữ liệu 1-Click từ Portal**: Modal *Nhập HTML Portal* gọn gàng, hỗ trợ chuyển nhanh từ hướng dẫn *Script 1-Click* sang nhập liệu; tự động làm sạch nhãn trạng thái chỗ trống.
- 🎯 **Lựa chọn môn học & Lớp linh hoạt**:
  - Tìm kiếm thông minh (fuzzy search không dấu / viết tắt) theo mã môn hoặc tên môn.
  - Lọc môn theo chuyên ngành (`CNTThuc`, `MMT`, `HTTT`, `KHDL`, `KHMT`, `KTPM`, `TGMT`) trích xuất từ mã lớp.
  - Môn được chọn tự động nhảy lên đầu danh sách để dễ theo dõi.
  - Tùy chọn **"Chọn lớp cụ thể"** qua Popup modal ở giữa màn hình hoặc để hệ thống tự động tìm lớp phù hợp nhất.
- 🚫 **Thuật toán Backtracking cắt tỉa sớm**: Loại bỏ 100% phương án trùng giờ giữa các ca Lý thuyết (`LT`) và Bài tập (`BT`), xử lý nhanh ngay cả khi chọn nhiều môn cùng lúc.
- 🏖️ **Tối ưu ngày nghỉ & Lịch học**:
  - Sắp xếp theo: *Nhiều ngày nghỉ nhất (học dồn)* hoặc *Ít ngày nghỉ nhất (rải đều)*.
  - Lọc ngày nghỉ bắt buộc (`T2` → `CN`).
- 🛡️ **Kiểm soát hạn mức tín chỉ & môn học**: Kiểm tra số môn tối đa (`SoMonMax`), số tín chỉ tối thiểu (mặc định `10`) và tối đa (`SoTCMax`); mở hộp thoại xác nhận khi vượt/thiếu ngưỡng.
- 📸 **Lịch biểu Calendar & Chi tiết lớp học**:
  - Lưới thời khóa biểu trực quan (`T2` → `CN`, `07:00` → `18:00`) hiển thị mã học phần, nhãn `LT`/`BT`, tên môn và mã lớp; bấm vào từng ô để xem thông tin chi tiết.
  - **Tải ảnh PNG**, **In / Lưu PDF**, và **Sao chép mã lớp** để đăng ký trực tiếp trên portal trường.

---

## 🚀 Hướng Dẫn Cài Đặt & Chạy Ứng Dụng

### Cách 1: Chạy nhanh bằng 1 lệnh script (Khuyên dùng)
Clone repository và chạy script `run.sh` (script sẽ tự động tạo môi trường ảo `venv`, cài đặt thư viện và khởi chạy ứng dụng):

```bash
git clone https://github.com/your-username/schedule-planner.git
cd schedule-planner
chmod +x run.sh
./run.sh
```

Truy cập: **`http://localhost:5000`**

---

### Cách 2: Cài đặt thủ công với Python Virtualenv

1. **Clone repository:**
   ```bash
   git clone https://github.com/your-username/schedule-planner.git
   cd schedule-planner
   ```

2. **Tạo và kích hoạt môi trường ảo (`venv`):**
   - **Linux / macOS:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   - **Windows (Command Prompt / PowerShell):**
     ```cmd
     python -m venv venv
     venv\Scripts\activate
     ```

3. **Cài đặt các thư viện cần thiết:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Khởi chạy ứng dụng:**
   ```bash
   python app.py
   ```
   Hoặc chạy với Gunicorn (Production):
   ```bash
   gunicorn -w 2 -b 0.0.0.0:5000 app:app
   ```

5. Mở trình duyệt và truy cập: **`http://localhost:5000`** (hoặc `http://127.0.0.1:5000`)

---

### Cách 3: Chạy bằng Docker / Docker Compose

Nếu máy tính đã cài đặt **Docker**:

```bash
# Sử dụng Docker Compose
docker compose up -d
```
Hoặc build Docker image thủ công:
```bash
docker build -t schedule-planner .
docker run -d -p 5000:5000 --name schedule-planner-app schedule-planner
```
Truy cập: **`http://localhost:5000`**

---

## ☁️ Hướng Dẫn Deploy Lên Cloud (Render, Railway, Fly.io, Heroku)

Dự án đã có sẵn `Dockerfile`, `Procfile` và `requirements.txt`.

### Deploy lên [Render.com](https://render.com):
1. Tạo tài khoản và chọn **New Web Service** &rarr; Kết nối Github Repository.
2. Cấu hình:
   - **Runtime**: `Python 3` hoặc `Docker`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
3. Nhấn **Create Web Service**.

### Deploy lên [Railway.app](https://railway.app):
1. Chọn **New Project** &rarr; **Deploy from GitHub repo**.
2. Railway sẽ tự động nhận diện `Procfile` / `Dockerfile` và deploy trong vài giây.

---

## 📋 Hướng Dẫn Lấy Dữ Liệu Từ Web Portal Trường

1. Mở trang **Đăng ký học phần** trên website portal của trường bạn.
2. Nhấn phím <kbd>F12</kbd> (hoặc click chuột phải chọn **Inspect / Kiểm tra**) &rarr; Chuyển sang tab **Console**.
3. Dán đoạn mã sau và nhấn <kbd>Enter</kbd>:

```javascript
copy((document.querySelector('[data-bind*="SoTCMax"], [data-bind*="SoMonMax"]')?.closest('.panel-default, .panel, .panel-body')?.outerHTML || document.querySelector('.panel.panel-default, .panel-body')?.outerHTML || '') + '\n' + (document.querySelector('#tblSinhVien, table')?.outerHTML || '')); alert('Đã sao chép danh sách môn học, số tín chỉ & số môn tối đa vào Clipboard!');
```

4. Quay lại giao diện webapp &rarr; Mở **Nhập HTML Portal** (hoặc bấm **Chuyển sang Nhập HTML Portal** ngay trong cửa sổ hướng dẫn) &rarr; Nhấn <kbd>Ctrl + V</kbd> &rarr; Nhấn **"Xử lý dữ liệu học phần"**.

---

## 📁 Cấu Trúc Thư Mục Dự Án

```
schedule_planner/
├── app.py                 # Flask server chính & API endpoints
├── parser.py              # Xử lý & trích xuất HTML, thời gian học phần, hạn mức tín chỉ
├── scheduler.py           # Thuật toán xếp lịch & kiểm tra xung đột thời gian
├── sample_data.py         # Dữ liệu mẫu demo
├── requirements.txt       # Danh sách thư viện Python
├── Dockerfile             # Cấu hình container Docker
├── docker-compose.yml     # Khởi chạy đa container nhanh
├── Procfile               # Cấu hình deploy cloud (Gunicorn)
├── run.sh                 # Script chạy tự động (tự tạo venv & cài package)
├── .gitignore             # File bỏ qua cho Git
├── .dockerignore           # File bỏ qua cho Docker
├── README.md              # Tài liệu hướng dẫn sử dụng
├── design-system/
│   └── MASTER.md          # Quy chuẩn Design System (Bento Grid, Multi-Theme Tokens, Typography)
└── templates/
    └── index.html         # Giao diện Single Page Application (HTML/Tailwind/CSS Tokens/JS)
```

---

## 📄 Giấy Phép (License)
Dự án được phân phối dưới giấy phép [MIT License](LICENSE).
