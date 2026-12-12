# Memo Quyết Định · Zenavi Support Copilot (Nhóm Hỗ trợ kỹ thuật L1)

> **Quyết định đề xuất: SỬA (Đề xuất có điều kiện trước khi chạy pilot mở rộng)**  
> *Ghi chú trạng thái dữ liệu:* Các chỉ số định lượng (`M1`–`M4`) hiện ở trạng thái `Chưa đo` theo dữ liệu thực tế; quyết định **Sửa** được đưa ra dựa trên quan sát quy trình hiện tại và điều kiện kiểm chứng trước khi mở rộng, khớp với [Dashboard Hành Động v2](dashboard-v2.md).

---

## 1. Triệu chứng và nguyên nhân gốc

- **Phạm vi ảnh hưởng:** Nhân viên Hỗ trợ kỹ thuật L1 sử dụng **Zenavi Support Copilot** trong 3 workflow: `W1` (Tra cứu & phản hồi ticket chuẩn), `W2` (Tóm tắt & chuyển cấp sang L2), và `W3` (Phân loại & gắn nhãn — giữ nguyên làm đối chứng).
- **Triệu chứng quan sát được:** Ở `W1` và `W2`, nhân viên L1 đã mở Copilot để lấy bản nháp nhưng vẫn phải tự mở lại kho tài liệu gốc để kiểm chứng và viết lại phần lớn câu trả lời; vào giờ cao điểm, nhân viên bỏ qua Copilot và làm thủ công hoàn toàn.
- **Hai nguyên nhân gốc được chọn:**
  1. **`A1` (Workflow & Sẵn sàng):** Copilot tách rời giao diện xử lý ticket và đầu ra không kèm trích dẫn nguồn/ngày cập nhật tài liệu, khiến bước tra cứu bị lặp lại hai lần.
  2. **`A2` (Tin cậy & Con người):** Thiếu cơ chế phân biệt bản nháp với nội dung đã duyệt, thiếu checklist kiểm tra và đường lui khi AI không đủ căn cứ, khiến rủi ro sai sót dồn lên L1.

## 2. Bằng chứng và framework phân tích

- **Bằng chứng hiện có & giới hạn:** Dựa trên quan sát luồng thao tác thực tế (`W1`, `W2`) cho thấy L1 phải sao chép qua lại giữa hai tab và không đối chiếu nhanh được nguồn tài liệu; chưa có checklist QA hay thẻ báo lỗi đầu ra AI. *Giới hạn:* Chưa có số liệu baseline định lượng trên quy mô lớn, nên toàn bộ các chỉ số `M1`–`M4` được đánh dấu `Chưa đo` và đưa vào kế hoạch đo 14 ngày đầu.
- **Framework đã dùng & tác động lên thiết kế:**
  - **Mollick (`Just Me` / `Delegated` / `Automated`):** Dùng để chốt ranh giới `A1` — giao AI tạo nháp có dẫn nguồn (`Delegated`), còn L1 giữ quyền kiểm chứng và phê duyệt gửi (`Just Me`), không tự động gửi thẳng ở `W1`.
  - **Chuỗi kiểm soát tin cậy (kết hợp rà ADKAR bậc *Ability/Reinforcement*):** Dùng cho `A2` để bổ sung 3 lớp kiểm soát (trước–trong–sau) và đường lui thủ công thay vì chỉ đào tạo nhắc nhân viên dùng nhiều hơn.

## 3. Can thiệp chính

1. **Xử lý `A1` (Bổ sung trích dẫn & chuẩn hóa nháp):** Gắn yêu cầu trích dẫn tên tài liệu + ngày hiệu lực vào mẫu prompt `W1` và khung tóm tắt 4 mục cố định cho `W2` (**Owner:** Knowledge Base Owner & Tech Lead; *xong khi* 100% nháp `W1`/`W2` có nguồn dẫn).
2. **Xử lý `A2` (Kiểm soát 3 thời điểm & đường lui):** Làm sạch nhãn hiệu lực kho KB trước khi AI đọc; áp dụng checklist 3 điểm trước khi gửi (có nguồn, khớp phiên bản, không suy đoán); gắn cờ `AI-Sai-Nguon` để QA rà mẫu 20%/tuần và KB Owner đóng lỗi trong 48h (**Owner:** Trưởng nhóm Support & QA). Nếu AI thiếu nguồn hoặc quá hạn, L1 chuyển thẳng về tra cứu KB thủ công.

## 4. Quyết định và căn cứ đo lường

- **Lý do chọn SỬA thay vì Tiếp tục mở rộng ngay:** Theo luật quyết định trong [Dashboard v2](dashboard-v2.md), chưa thể mở rộng toàn đội khi chưa có baseline `M1`–`M4` và chưa khắc phục việc thiếu trích dẫn nguồn (`A1`) cùng lớp kiểm soát rủi ro (`A2`). Mở rộng dựa trên lượt mở công cụ khi chất lượng chưa kiểm chứng sẽ làm tăng tỷ lệ làm lại (`M4`) và rủi ro sai thông tin (`M2`).
- **Ngưỡng kích hoạt chuyển trạng thái:**
  - **Chỉ được Tiếp tục mở rộng** sau pilot 30–60 ngày khi đạt đồng thời: `M1` (tỷ lệ nháp đạt checklist 3 điểm) **≥ 75%**, `M2` (lỗi nghiêm trọng) **≤ 1%**, `M3` (thời gian xử lý trung vị) **giảm ≥ 20%** so với baseline, và `M4` (tỷ lệ làm lại) **không tăng** so với baseline.
  - **Chuyển sang DỪNG ngay** nếu `M2 > 2%`, có ≥ 1 sự cố lộ PII/sai chính sách nghiêm trọng, hoặc sau 2 vòng sửa (hết ngày 60) mà `M1 < 60%` và `M4` xấu hơn baseline > 5 điểm %.

## 5. Việc tiếp theo (Next Steps)

| Việc cần làm | Người phụ trách | Thời hạn | Cách kiểm lại |
|---|---|---|---|
| Rà soát, gắn nhãn `Còn hiệu lực` / loại bỏ tài liệu lỗi thời trong kho KB | Knowledge Base Owner | Ngày 1–10 (Chặng 0–30) | Tỷ lệ tài liệu hết hạn còn lại ≤ 20% trước khi mở pilot |
| Ban hành mẫu prompt có trích dẫn (`W1`), khung 4 mục (`W2`) và checklist 3 điểm | Tech Lead & Trưởng nhóm Support | Ngày 10–14 (Chặng 0–30) | Kiểm tra thử trên 10 ticket mẫu đều hiển thị đủ tên tài liệu + ngày |
| Đo baseline `M1`–`M4` trên ≥ 50 ticket hợp lệ/workflow (không dùng số ước lượng) | QA & Trưởng nhóm Support | Ngày 1–14 (Chặng 0–30) | Đủ 4 dòng baseline trong Khối B, đúng cùng định nghĩa ca |
| Chạy pilot kiểm soát trên nhóm nhỏ (3–5 L1) và họp rà ngưỡng lần 1 | Trưởng nhóm Support, QA, KB Owner | Ngày 31–45 (Chặng 31–60) | Đối chiếu số liệu `M1`–`M4` giữa kỳ với luật Tiếp tục / Sửa / Dừng |

---

### Ghi chú sử dụng AI trong quá trình làm bài
- **Mục đích sử dụng:** Dùng trợ lý AI để rà soát cấu trúc dashboard/memo theo [RUBRIC.md](../RUBRIC.md), kiểm tra tính nhất quán giữa mã nguyên nhân (`A1`, `A2`), mã workflow (`W1`–`W3`) và mã chỉ số (`M1`–`M4`).
- **Phần giữ/sửa và kiểm tra lại:** Nhóm tự chốt phạm vi tình huống, đánh dấu rõ toàn bộ các chỉ số chưa có dữ liệu đo thực tế là `Chưa đo` (không dùng số liệu giả lập), và tự đối chiếu lại từng dòng giữa `dashboard-v2.md` và `decision-memo.md` trước khi nộp.
