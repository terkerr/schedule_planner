# Design System Master — TKB Creator & Optimizer (`schedule_planner`)

> Tài liệu chuẩn hóa giao diện (Single Source of Truth) cho toàn bộ dự án, xây dựng theo kiến trúc **Bento Box Grid** với hệ thống **Multi-Theme Token** (`light`, `dark`, `pop`).

---

## 1. Layout & Information Architecture

- **Mô hình bố cục**: Bento Dashboard 2 cột bất đối xứng trên Desktop (`max-w-[1440px] mx-auto`), thu gọn 1 cột trên Mobile/Tablet (`grid-cols-1 lg:grid-cols-12`).
  - **Header gọn**: Chứa logo/tiêu đề, **Theme Switcher** (3 chế độ: Sáng / Tối / Pop), nút mở **Import HTML Modal**, nút *Script 1-Click*, *Dữ liệu mẫu*, *Tải ảnh PNG* / *In PDF*.
  - **Thu gọn phần Import HTML**: Toàn bộ vùng nhập mã HTML từ Portal (`textarea`, tải file `.html/.txt`, nút xử lý) được đặt trong **Modal Dialog** thay vì hiển thị trực tiếp trên trang chính, giúp không gian làm việc gọn gàng.
  - **Cột trái (`lg:col-span-4`, ~35%)**:
    1. Bento Tile *Giới hạn học kỳ* (Số môn tối đa, Số TC tối thiểu mặc định `10`, Số TC tối đa).
    2. Bento Tile *Danh sách học phần khả dụng* (ô tìm kiếm, danh sách môn học cuộn nội bộ `max-h-[440px]`, nút *Tùy chỉnh lớp* mở modal chọn lớp, nút CTA *Tạo & Xếp Thời Khóa Biểu*).
  - **Cột phải (`lg:col-span-8`, ~65%)**:
    1. **Unified Workspace Card** (1 `.bento-card` liền mạch gồm 3 tầng phân tách bằng đường kẻ nội bộ): Toolbar (Sắp xếp, Lọc ngày nghỉ `T2..CN`, Export) → Thanh điều hướng phương án (`1 / N` + Badges) → Lưới Thời Khóa Biểu tuần (07:00 – 18:00, `44px/giờ` gọn mắt với cột giờ `88px` + 7 cột thứ rộng rãi, bấm vào từng lớp mở `#slotDetailModal`).
    2. Bento Tile *Bảng danh sách lớp học phần* trong phương án hiện tại + nút *Sao chép mã lớp*.

---

## 2. Unified Typography System

Sử dụng thống nhất một hệ thống font chữ có hỗ trợ đầy đủ tập ký tự `vietnamese` cho cả 3 theme, tránh lỗi rơi font (fallback) hoặc chồng dấu tiếng Việt:

- **Heading (`--font-heading`)**: `Be Vietnam Pro` (Weights: `600`, `700`, `800`) — thiết kế chuyên biệt cho tiếng Việt, sắc nét ở tiêu đề Bento tile, số thống kê tín chỉ và tên môn trên lưới TKB.
- **Body (`--font-body`)**: `Inter` (Weights: `400`, `500`, `600`, `700`) — có tập `vietnamese` chuẩn, tối ưu độ dễ đọc cho nhãn form, danh sách học phần và bảng dữ liệu trên cả nền sáng lẫn nền tối.
- **Monospace (`--font-mono`)**: `JetBrains Mono` (Weights: `500`, `600`) — dùng cho mã học phần (`IT003`), mã lớp (`IT003.O11`), khung giờ (`07:30-10:00`) và đoạn script console.

```html
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@600;700;800&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet" />
```

### Type Scale
| Vai trò | Font | Size | Weight | Line Height |
| :--- | :--- | :--- | :--- | :--- |
| App Title (`h1`) | Be Vietnam Pro | `20px` (`1.25rem`) | `700` / `800` | `1.3` |
| Section / Tile Title (`h2`) | Be Vietnam Pro | `16px` (`1rem`) | `700` / `800` | `1.4` |
| Stat KPI Number | Be Vietnam Pro | `20px–24px` | `700` / `800` | `1.2` |
| Body / Table / Control | Inter | `14px` (`0.875rem`) | `400` / `600` | `1.5` |
| Sub-label / Badge | Inter | `12px` (`0.75rem`) | `500` / `700` | `1.4` |
| Course Code / Time Slot | JetBrains Mono | `11px–12px` | `500` / `600` | `1.3` |

---

## 3. Multi-Theme Color Tokens

Chuyển đổi theme thông qua thuộc tính `data-theme="light" | "dark" | "pop"` trên thẻ `<html>` và lưu vào `localStorage` (`tkb-theme`).

### 3.1. Bảng màu cơ sở & Semantic Tokens theo từng Theme

| CSS Token | `light` (Academic Clean) | `dark` (OLED Focus) | `pop` (Neubrutalism) |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F8FAFC` | `#020617` | `#EEF2FF` |
| `--bg-card` | `#FFFFFF` | `#1B2336` | `#FFFFFF` |
| `--bg-muted` | `#F1F5FD` | `#272F42` | `#E0E7FF` |
| `--text-primary` | `#0F172A` | `#F8FAFC` | `#1E1B4B` |
| `--text-secondary` | `#475569` | `#94A3B8` | `#334155` |
| `--color-primary` | `#2563EB` | `#22C55E` | `#4F46E5` |
| `--on-primary` | `#FFFFFF` | `#020617` | `#FFFFFF` |
| `--color-accent` | `#059669` | `#38BDF8` | `#EA580C` |
| `--on-accent` | `#FFFFFF` | `#020617` | `#FFFFFF` |
| `--color-danger` | `#DC2626` | `#EF4444` | `#DC2626` |
| `--border-color` | `#E4ECFC` | `#334155` | `#000000` |
| `--logo-bg` / `--logo-color` | `#F1F5FD` / `#2563EB` | `rgba(34,197,94,0.15)` / `#22C55E` | `#FFEB3B` / `#000000` |
| `--badge-valid-bg` / `-text` | `#ECFDF5` / `#059669` | `rgba(34,197,94,0.15)` / `#4ADE80` | `#4ECDC4` / `#000000` |
| `--table-head-bg` / `-text` | `#F1F5FD` / `#0F172A` | `#272F42` / `#F8FAFC` | `#FFEB3B` / `#000000` |
| `--day-off-bg` / `-text` | `#ECFDF5` / `#059669` | `rgba(15,23,42,0.7)` / `#38BDF8` | `#4ECDC4` / `#000000` |
| `--slot-subtext` | `#475569` | `#94A3B8` | `#000000` |

### 3.2. Bảng màu các khối môn học trên Lưới TKB (`slot-1` .. `slot-4`)

| Slot | `light` (Bg / Border / Text) | `dark` (Bg / Border / Text) | `pop` (Bg / Border / Text) |
| :--- | :--- | :--- | :--- |
| **Slot 1** | `#EFF6FF` / `#2563EB` / `#1D4ED8` | `rgba(6,78,59,0.55)` / `#22C55E` / `#4ADE80` | `#FFEB3B` / `#000000` / `#000000` |
| **Slot 2** | `#ECFDF5` / `#059669` / `#047857` | `rgba(12,74,110,0.55)` / `#38BDF8` / `#7DD3FC` | `#4ECDC4` / `#000000` / `#000000` |
| **Slot 3** | `#EEF2FF` / `#4F46E5` / `#4338CA` | `rgba(76,29,149,0.45)` / `#A78BFA` / `#C4B5FD` | `#818CF8` / `#000000` / `#000000` |
| **Slot 4** | `#FFFBEB` / `#D97706` / `#B45309` | `rgba(120,53,15,0.45)` / `#FBBF24` / `#FCD34D` | `#FF6B6B` / `#000000` / `#000000` |

---

## 4. Spacing, Border-Radius & Elevation Tokens

Tuân thủ nhịp spacing **4px / 8px** (`gap-2` = 8px, `gap-3` = 12px, `gap-4` = 16px, `p-4` = 16px, `p-6` = 24px).

| Token | `light` | `dark` | `pop` |
| :--- | :--- | :--- | :--- |
| `--border-width` | `1px` | `1px` | `2.5px` |
| `--radius-card` | `20px` | `20px` | `14px` |
| `--radius-ctrl` | `12px` | `12px` | `10px` |
| `--shadow-card` | `0 2px 10px rgba(15,23,42,0.04)` | `0 4px 20px rgba(0,0,0,0.35)` | `4px 4px 0px #000000` |
| `--shadow-btn` | `0 1px 2px rgba(15,23,42,0.06)` | `none` | `2.5px 2.5px 0px #000000` |

---

## 5. Component Specifications & Rules

### 5.1. Bento Card (`.bento-card`)
- Dùng `background: var(--bg-card)`, `border: var(--border-width) solid var(--border-color)`, `border-radius: var(--radius-card)`, `box-shadow: var(--shadow-card)`.
- Padding chuẩn: `16px` (`p-4`) cho các tile dữ liệu, `24px` (`p-6`) cho Modal.

### 5.2. Buttons & Theme Switcher (`.ui-btn`)
- Kích thước chuẩn: `px-3.5 py-2 text-xs font-bold` (nút phụ/toolbar) hoặc `py-2.5 text-sm font-bold` (CTA chính).
- Mọi nút chỉ có icon (ví dụ nút `‹`, `›`, nút đóng `✕`) **bắt buộc** có `aria-label` rõ ràng.
- Hiệu ứng hover:
  - `light` / `dark`: `translateY(-1px)`.
  - `pop`: `translate(-1px, -1px)` với `box-shadow: 3.5px 3.5px 0px #000000`; active lún xuống `translate(1.5px, 1.5px)` kèm `box-shadow: 1px 1px 0px #000000`.
- Theme Switcher dùng segmented pill (`role="group"`, `aria-label="Chuyển đổi giao diện"`). Ở `pop`, pill active tô `#FFEB3B` chữ đen `#000000` viền `2px solid #000000`.

### 5.3. Course List Item (`.course-item`)
- Dùng `var(--bg-muted)` ở `light` / `dark`.
- Ở `pop`, các thẻ môn học dùng màu nền tint nhẹ theo chu kỳ 4 màu pop (`rgba(255,235,59,0.35)`, `rgba(255,107,107,0.25)`, `rgba(78,205,196,0.30)`, `rgba(129,140,248,0.28)`) và badge mã môn (`.course-code-badge`) nền đen `#000000` chữ trắng `#FFFFFF`.

### 5.4. Timetable Header & Slot Block (`.slot-box`)
- Tiêu đề cột ngày (`.day-head-pill`): ở `pop`, mỗi cột Thứ là một ô viền đen `2px solid #000`, riêng cột `Giờ` nền `#000` chữ trắng `#FFF`, cột ngày nghỉ nền `#4ECDC4` chữ đen.
- Slot Block:
  - Ở `light` và `dark`: viền đồng nhất `1px` theo `--slot-X-border` (không dùng thanh viền trái dày).
  - Ở `pop`: viền đen `2.5px` toàn khối kèm `box-shadow: 3px 3px 0px #000000`, nhãn mã học phần nền đen `#000000` chữ trắng `#FFFFFF`.
  - Nội dung hiển thị trên ô lưới: sắp xếp gọn từ trên xuống (`justify-start gap-1`), gồm 3 dòng cân đối:
    1. Hàng trên: **Mã học phần** (`course_code`) + badge **`LT`** / **`BT`**.
    2. Hàng giữa: **Tên môn học** (`course_name`, tối đa 2 dòng).
    3. Hàng dưới: **Mã lớp học phần** (`class_code`, font `JetBrains Mono` `11px`).
  - Không hiển thị giờ học (đã có trên trục trái) hay sĩ số; click vào ô để xem chi tiết đầy đủ trong `#slotDetailModal`.

### 5.5. Modal Dialogs (Import HTML, Script 1-Click, Chọn lớp HP & Chi tiết ca học)
- Backdrop: `fixed inset-0 z-50 bg-black/50 backdrop-blur-sm`.
- Khung modal tái sử dụng `.bento-card`, hỗ trợ đóng bằng nút `✕` hoặc phím `Escape`.
- **Script 1-Click Modal (`#helperModal`)**: Có nút chuyển trực tiếp sang `#importModal` (`switchHelperToImport()`) mà không cần đóng thủ công rồi bấm lại.
- **Slot Detail Modal (`#slotDetailModal`)**: Mở khi click vào một khối lớp trên lưới TKB, hiển thị mã môn, tên môn, số TC, mã lớp HP, ca học đang xem, lịch `LT`/`BT` đầy đủ và nút sao chép mã lớp (không xử lý/hiển thị sĩ số hay tình trạng còn chỗ).
- **Limit Confirmation Modal (`#limitConfirmModal`)**: Thay thế `confirm()`/`alert()` mặc định của trình duyệt khi số môn hoặc tổng tín chỉ nằm ngoài ngưỡng cho phép, hiển thị chi tiết vi phạm và 2 nút *Hủy yêu cầu* / *Đồng ý, tiếp tục tạo lịch*.

### 5.6. Accessibility & Icons Checklist
- **Icons**: Dùng SVG vector (ưu tiên Phosphor / Heroicons / inline SVG); **không dùng emoji** làm icon điều hướng hay nút bấm. Icon trang trí đi kèm chữ dùng `aria-hidden="true"`.
- **Contrast**: Độ tương phản chữ thường tối thiểu `4.5:1` trên cả 3 theme.
- **Reduced Motion**: Tôn trọng `@media (prefers-reduced-motion: reduce)` bằng cách tắt `transition` khi người dùng bật chế độ giảm chuyển động.
