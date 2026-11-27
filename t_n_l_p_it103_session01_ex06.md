# [Tên Lớp]_IT103_Session01_Ex06

## Phần 1: Rà soát phát hiện lỗi

### 1.1. Đánh giá khung C.R.A.F.T trên 3 Prompt đã gửi

| Prompt | Thành phần thiếu / yếu | Phân tích chi tiết |
| :--- | :--- | :--- |
| **P1** | Thiếu **Context, Role, Format, Tone** (chỉ có *Action* quá chung chung) | Không nêu rõ màn hình hiển thị, tình huống lỗi cụ thể (quán đóng cửa), giới hạn ký tự thiết kế hay giọng điệu thương hiệu. |
| **P2** | Yếu **Format**, thiếu thông tin **Context** | *Format* chỉ ghi "Ngắn gọn" mà không chốt số ký tự tối đa ($\le 20$ ký tự) nên AI viết tràn nút; *Context* chưa nói rõ đây là nút chính xác nhận đặt đơn. |
| **P3** | Thiếu **Role**, thiếu dữ liệu đầu vào trong **Context** | Thiếu vai trò *UX Copywriter* để định hình tư duy viết UI; *Context* chưa cung cấp giá trị giỏ hàng hiện tại (64.000đ tiền món) khiến AI tự tính toán và sai lệch. |

### 1.2. Phát hiện lỗi trên 3 bản nháp của AI

| Bản nháp | Loại lỗi mắc phải | Chi tiết sai sót |
| :--- | :--- | :--- |
| **D1** (Nhắc ưu đãi) | **Sai lệch số liệu / toán học** | Tính nhầm số tiền món cần mua thêm là **26.000đ** (do lấy $100.000\text{đ} - 80.000\text{đ}$ hoặc cộng trừ nhầm với phí ship). Theo quy tắc nghiệp vụ, mức ưu đãi chỉ tính trên tiền món ăn nên số tiền chính xác phải là $100.000\text{đ} - 64.000\text{đ} = \mathbf{36.000\text{đ}}$. |
| **D2** (Nút CTA) | **Tràn số lượng ký tự thiết kế** | Câu gốc `"Xác nhận đặt món và thanh toán 80.000đ ngay"` dài **43 ký tự**, vượt quá giới hạn tối đa 20 ký tự của nút CTA tới **23 ký tự**, gây vỡ giao diện (tràn chữ / bị cắt dấu `...`). |
| **D3** (Báo quán đóng cửa) | **Vi phạm Heuristic #9** (Giúp người dùng nhận biết, chẩn đoán và phục hồi lỗi) | 1. **Đổ lỗi người dùng:** Dùng cụm *"vì bạn đặt quá muộn"* tạo cảm giác trách móc khách hàng.<br>2. **Dùng mã lỗi kỹ thuật vô nghĩa:** Đưa mã *"Lỗi 503"* không có giá trị giải thích với người dùng phổ thông.<br>3. **Thiếu lối ra (giải pháp):** Không gợi ý hành động tiếp theo (như tìm quán tương tự) để người dùng tiếp tục đặt món. |

---

## Phần 2: Nội dung chuẩn hóa

### 2.1. Chuẩn hóa Prompt P1 theo đầy đủ 5 thành phần C.R.A.F.T

* **Context:** Màn hình Giỏ hàng trên ứng dụng đặt đồ ăn ShopeeFood. Người dùng đang xem giỏ hàng nhưng quán ăn vừa chuyển sang trạng thái đóng cửa / ngừng nhận đơn.
* **Role:** Bạn là một Senior UX Copywriter giàu kinh nghiệm thiết kế microcopy cho ứng dụng thương mại điện tử và giao đồ ăn.
* **Action:** Viết 1 câu thông báo lỗi giải thích rõ tình trạng quán đã đóng cửa và gợi ý người dùng tìm quán tương tự để đặt món.
* **Format:** Một câu văn hoàn chỉnh, tối đa 60 ký tự (tính cả khoảng trắng và dấu câu), không chứa mã lỗi kỹ thuật.
* **Tone:** Thân thiện, lịch sự, hỗ trợ tích cực và tuyệt đối không đổ lỗi cho người dùng.

### 2.2. Viết lại 3 nội dung chuẩn UI

1. **Sửa lại D1 (Dòng nhắc ưu đãi — Giới hạn $\le 60$ ký tự):**
   * **Nội dung:** `Mua thêm 36.000đ để được giảm 15.000đ phí giao hàng.`
   * **Ghi chú độ dài:** **52 ký tự** (đã tính khoảng trắng và dấu câu; đạt chuẩn $\le 60$ ký tự và đúng số tiền $36.000\text{đ}$).

2. **Sửa lại D2 (Nút bấm CTA — Giới hạn $\le 20$ ký tự):**
   * **Nội dung:** `Đặt đơn • 80.000đ`
   * **Ghi chú độ dài:** **17 ký tự** (đã tính khoảng trắng và ký tự phân cách; đạt chuẩn $\le 20$ ký tự, thể hiện rõ hành động đặt đơn và tổng thanh toán $80.000\text{đ}$).

3. **Sửa lại D3 (Thông báo quán đóng cửa — Giới hạn $\le 60$ ký tự):**
   * **Nội dung:** `Quán hiện đang đóng cửa. Bạn hãy tìm quán khác nhé.`
   * **Ghi chú độ dài:** **51 ký tự** (đã tính khoảng trắng và dấu câu; đạt chuẩn $\le 60$ ký tự, ngôn ngữ tự nhiên, không đổ lỗi, bỏ mã lỗi 503 và có gợi ý lối ra).

---

## Thông tin nộp bài

* **Tên file / tài liệu:** `[Tên Lớp]_IT103_Session01_Ex06`
* **Link FigJam / Google Docs / Notion (quyền xem công khai):** `[Dán 01 link công khai tại đây]`