# Dashboard Hành Động v2 · AI Adoption & Change Management

> **Trạng thái hồ sơ:** Thiết kế can thiệp & kế hoạch đo lường cho giai đoạn chuẩn bị pilot (các chỉ số định lượng đang ở trạng thái `Chưa đo`, có kế hoạch đo cụ thể trong Khối B; không sử dụng số liệu giả lập).

---

## 1. Khóa phạm vi (Scope)

- **Công cụ AI:** **Zenavi Support Copilot** — trợ lý AI nội bộ tích hợp tính năng tra cứu kho tài liệu hướng dẫn (Knowledge Base) và gợi ý bản nháp phản hồi/tóm tắt ticket.
- **Nhóm người dùng chính:** **Nhân viên Hỗ trợ kỹ thuật L1** (tuyến đầu tiếp nhận và xử lý yêu cầu hỗ trợ).
  - *Phân biệt vai trò liên quan:* Người quyết định (Trưởng nhóm Support), Người chịu trách nhiệm dữ liệu (Knowledge Base Owner), Người nhận chuyển cấp (Kỹ thuật L2).
- **Mục tiêu công việc:** Rút ngắn thời gian xử lý ticket đạt chuẩn và giảm tỷ lệ làm lại/chuyển cấp sai, với điều kiện đầu ra gửi tới người yêu cầu phải chính xác theo tài liệu hiện hành.
- **Đơn vị quan sát & quy tắc lọc ca:** **1 ticket hợp lệ** trên hệ thống hỗ trợ.
  - *Đưa vào:* Ticket do người dùng cuối gửi đến hàng đợi L1 trong ca làm việc.
  - *Loại trừ:* Ticket tạo trùng, spam, hoặc ticket tự động đóng do người dùng hủy trước khi L1 tiếp nhận (tránh làm méo mẫu số).

### Danh sách Workflow trong phạm vi

| Mã & Tên | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại | Đầu ra & điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| **W1 · Tra cứu & phản hồi ticket chuẩn** | Ticket mới vào hàng đợi L1 | Mô tả lỗi của người dùng + tài liệu hướng dẫn nội bộ | L1 đọc ticket → mở Copilot ở tab riêng để hỏi → đọc gợi ý → mở lại kho tài liệu kiểm chứng → tự sửa/viết phản hồi → gửi | Phản hồi đúng tài liệu, người dùng xác nhận giải quyết xong → trạng thái `Resolved` | Ticket liên quan sự cố hạ tầng diện rộng hoặc yêu cầu thay đổi quyền hệ thống (chuyển thẳng L2) |
| **W2 · Tóm tắt & chuyển cấp ticket sang L2** | L1 xác định ticket vượt thẩm quyền/kiến thức L1 | Chuỗi trao đổi ticket + log lỗi đính kèm | L1 nhờ Copilot tóm tắt → rà soát lại toàn bộ lịch sử để bổ sung thông tin thiếu → điền form chuyển cấp → gửi sang L2 | Phiếu chuyển cấp đủ ngữ cảnh (mô tả lỗi, bước đã thử, log) được L2 tiếp nhận (`Escalated`) | Yêu cầu bảo mật khẩn cấp (xử lý qua kênh trực sự cố riêng) |
| **W3 · Phân loại & gắn nhãn ticket mới** | Ticket mới tạo chưa có nhãn | Tiêu đề + nội dung mô tả ban đầu | L1 đọc lướt nội dung → chọn danh mục và mức độ ưu tiên thủ công (chưa dùng AI đồng bộ) | Ticket có đúng nhãn danh mục và mức ưu tiên trong hàng đợi | Ticket nội bộ từ bộ phận khác gửi qua email ngoài hệ thống |

### Triệu chứng quan sát được

Nhân viên Hỗ trợ kỹ thuật L1 ở bước **soạn phản hồi (`W1`)** và **tóm tắt chuyển cấp (`W2`)** đã mở **Zenavi Support Copilot** để lấy bản nháp, nhưng sau đó vẫn phải tự mở lại kho tài liệu gốc để kiểm chứng và viết lại phần lớn câu trả lời thủ công; vào giờ cao điểm nhiều ticket, nhân viên bỏ qua Copilot để làm hoàn toàn theo cách cũ. *(Trạng thái số đo: `Chưa đo` tỷ lệ thực tế trên toàn đội — cần đo baseline trong 14 ngày đầu của lộ trình 0–30 ngày.)*

### Hồ sơ bằng chứng và giới hạn

| Bằng chứng | Trạng thái hiện tại | Cách kiểm tra lại trước khi mở rộng |
|---|---|---|
| Quan sát thao tác L1 ở W1/W2 | Đã ghi nhận về mặt quy trình: copy qua tab Copilot, tìm lại KB, viết lại và có xu hướng bỏ qua khi cao điểm | Ghi ngày quan sát, người quan sát, workflow và số ticket hợp lệ vào log ẩn danh |
| Rà soát QA đầu ra AI | Chưa có mẫu định lượng đủ lớn; chưa có checklist 3 điểm trước can thiệp | QA lấy mẫu 20% ticket có dùng Copilot mỗi tuần và ghi M1, M2, M4 |
| Baseline thời gian xử lý | Chưa đo | Xuất timestamp cho tối thiểu 50 ticket hợp lệ mỗi workflow trong 14 ngày đầu, tính riêng W1 và W2 |
| Tỷ lệ bỏ qua Copilot khi cao điểm | Chưa đo | Gắn sự kiện “không dùng AI” vào log ca và đối chiếu với khung giờ/tải ticket |

> Không dùng các nhận định trên như số liệu đại diện toàn đội. Nếu chưa có log hoặc phỏng vấn được phép, giữ trạng thái `Chưa đo` và chỉ dùng kế hoạch đo để ra quyết định.

---

## 2. Chẩn đoán 5 vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| **Sẵn sàng** | Kho tài liệu có sẵn nhưng chưa gắn rõ ngày hiệu lực/phiên bản trong câu trả lời của Copilot; công cụ nằm ở tab tách rời hệ thống ticket. | Tỷ lệ tài liệu đã lỗi thời trong kho KB hiện tại là bao nhiêu. | **Có tín hiệu** |
| **Workflow** | Ở `W1` và `W2`, L1 phải sao chép nội dung qua lại giữa hệ thống ticket và Copilot; kết quả AI không dẫn link trực tiếp tới đoạn tài liệu gốc nên L1 phải tìm lại từ đầu. | Thời gian trung vị bị đội thêm do thao tác chuyển tab và kiểm chứng lại. | **Có tín hiệu** |
| **Con người** | Nhân viên L1 sẵn sàng thử công cụ lúc rảnh nhưng quay lại cách thủ công khi nhiều việc vì thấy mất công kiểm tra lại mà không chắc AI đúng. | Mức độ khác biệt kỹ năng viết prompt giữa L1 mới và L1 lâu năm. | **Có tín hiệu** |
| **Tin cậy** | Chưa có cơ chế tách biệt bản nháp AI với nội dung đã duyệt; chưa có quy tắc xử lý khi AI trả lời nghe hợp lý nhưng thiếu căn cứ (hallucination). | Tỷ lệ đầu ra AI thô bị sai hoặc thiếu căn cứ trên mẫu ticket thực tế. | **Có tín hiệu** |
| **Đo lường** | Hệ thống hiện chỉ ghi nhận lượt mở/lượt hỏi Copilot, chưa đo tỷ lệ nháp AI dùng được, tỷ lệ sửa lại hoặc thời gian xử lý theo từng workflow. | Baseline cụ thể cho `W1`, `W2`, `W3` theo cùng định nghĩa ca. | **Chưa đủ dữ liệu** |

---

## 3. Khối A · Chẩn đoán – Can thiệp

| Mã | Triệu chứng & Vùng | Workflow | Bằng chứng & Hạn chế | Nguyên nhân gốc | Framework chọn & Lý do | Can thiệp chính & Người phụ trách | Chỉ số liên kết |
|---|---|---|---|---|---|---|---|
| **A1** | L1 mở AI lấy nháp nhưng phải mở lại kho tài liệu kiểm chứng và viết lại thủ công (`Workflow`, `Sẵn sàng`) | `W1`, `W2` | **Quan sát quy trình:** L1 phải copy nội dung sang tab Copilot, đầu ra không kèm trích dẫn nguồn/ngày cập nhật tài liệu nên L1 không đối chiếu nhanh được. *Hạn chế:* Chưa có số đo thời gian làm lại trên tập mẫu lớn (sẽ đo ở mốc 0–30 ngày). | Copilot tách rời khỏi giao diện xử lý ticket và thiếu trích dẫn nguồn/phiên bản tài liệu ngay trong câu trả lời, làm bước tra cứu bị nhân đôi. | **Mollick (`Just Me` / `Delegated` / `Automated`):** Chọn để phân định rõ việc AI chỉ làm bước tạo nháp có dẫn nguồn (`Delegated`), còn L1 giữ quyền kiểm chứng và gửi (`Just Me`), tránh kỳ vọng AI tự động hoàn toàn ở bước có rủi ro sai thông tin. | Bổ sung khung trích dẫn nguồn + ngày cập nhật tài liệu vào mẫu prompt/gợi ý cho `W1`, `W2`; chuẩn hóa mẫu tóm tắt 4 dòng cho `W2`. **Owner:** Knowledge Base Owner & Tech Lead. *Xong khi:* 100% nháp AI ở `W1`/`W2` kèm tên tài liệu & ngày cập nhật. | `M1`, `M3` |
| **A2** | L1 bỏ qua AI khi gấp vì ngại rủi ro sai sót và mất công rà lỗi (`Tin cậy`, `Con người`) | `W1`, `W2` | **Quan sát quy trình & rà soát QA:** Chưa có checklist kiểm tra đầu ra AI và chưa có tuyến xử lý riêng khi AI thiếu căn cứ; L1 tự chịu trách nhiệm nếu gửi sai nên chọn làm thủ công cho an toàn. *Hạn chế:* Chưa thống kê được tỷ lệ ca L1 bỏ qua AI theo khung giờ. | Thiếu chuỗi kiểm soát tin cậy (trước–trong–sau) và đường lui rõ ràng khi AI không đủ căn cứ, khiến rủi ro dồn hết lên nhân viên L1. | **Chuỗi kiểm soát tin cậy** (kết hợp rà **ADKAR** bậc *Ability/Reinforcement*): Chọn vì đào tạo thêm không giải quyết được nếu thiếu cơ chế chặn lỗi và bảo vệ người thực hiện trong ca thật. | Thiết lập checklist 3 điểm kiểm tra trước khi gửi (`W1`), quy tắc dừng/chuyển cấp khi thiếu nguồn, và kênh gắn cờ lỗi AI để KB Owner cập nhật. **Owner:** Trưởng nhóm Support & QA. *Xong khi:* Quy trình 3 lớp kiểm soát được ban hành và áp dụng cho toàn bộ ca pilot. | `M2`, `M4` |

---

## 4. Thiết kế can thiệp (AS-IS vs TO-BE, Kiểm soát & Bàn giao)

### 4.1. Luồng AS-IS và TO-BE theo từng Workflow

| Workflow | AS-IS (Hiện tại) | TO-BE (Đề xuất can thiệp) | Phân công Người – AI | Bàn giao & Đường lui |
|---|---|---|---|---|
| **W1 · Tra cứu & phản hồi ticket chuẩn** | L1 nhận ticket → copy sang tab Copilot → nhận nháp không có nguồn → tự tìm lại tài liệu gốc → viết lại phản hồi → gửi. | L1 nhận ticket → chạy mẫu prompt chuẩn gắn yêu cầu trích nguồn + ngày cập nhật → AI tạo nháp kèm trích dẫn (`Delegated`) → L1 đối chiếu nhanh 3 điểm theo nguồn dẫn (`Just Me`) → chỉnh sửa (nếu cần) và phê duyệt gửi. | **AI (`Delegated`):** Tạo nháp + liệt kê trích dẫn tài liệu.<br>**L1 (`Just Me`):** Đối chiếu nguồn, quyết định chỉnh sửa & bấm gửi. | **Đường lui:** Nếu Copilot báo không tìm thấy tài liệu hoặc trích dẫn cũ hơn quy định, L1 bỏ qua nháp AI, tra cứu trực tiếp KB và gắn cờ thiếu tài liệu cho KB Owner xử lý trong 24h. |
| **W2 · Tóm tắt & chuyển cấp L2** | L1 nhờ AI tóm tắt tự do → thiếu thông tin log/bước đã thử → L1 đọc lại toàn bộ lịch sử để tự viết phiếu chuyển cấp. | AI tạo tóm tắt theo khung cố định 4 mục (Triệu chứng, Bước L1 đã thử, Log/Mã lỗi, Câu hỏi cần L2 xử lý) (`Delegated`) → L1 kiểm tra đủ 4 mục (`Just Me`) → chuyển L2. | **AI (`Delegated`):** Gom lịch sử thành 4 mục chuẩn.<br>**L1 (`Just Me`):** Xác nhận tính đầy đủ trước khi chuyển cấp. | **Bàn giao:** Chuyển sang hàng đợi L2 khi ticket quá thẩm quyền L1; L2 phản hồi tiếp nhận trong SLA nội bộ. Nếu tóm tắt AI thiếu log, L1 đính kèm log gốc thủ công trước khi gửi. |
| **W3 · Phân loại & gắn nhãn** | L1 đọc và chọn nhãn thủ công hoàn toàn. | *Giữ nguyên ở giai đoạn pilot đầu* (chưa đưa AI vào tự động gắn nhãn để tập trung giải quyết điểm nghẽn `W1`, `W2` trước; chỉ theo dõi làm dữ liệu đối chứng). | **L1 (`Just Me`):** Thực hiện thủ công như hiện tại. | Không thay đổi tuyến bàn giao hiện tại; đánh giá lại ở mốc 61–90 ngày nếu `W1`, `W2` ổn định. |

### 4.2. Kiểm soát tin cậy ở 3 thời điểm

| Thời điểm | Cơ chế kiểm soát | Người chịu trách nhiệm | Dấu hiệu theo dõi |
|---|---|---|---|
| **1. Trước khi AI xử lý** | Chỉ dùng tài liệu KB đã được gắn nhãn `Còn hiệu lực`; cấm đưa thông tin định danh cá nhân (PII) của khách hàng vào prompt; ticket ngoài phạm vi (hạ tầng/bảo mật) đi thẳng quy trình chuyển cấp. | Knowledge Base Owner & L1 | Số tài liệu quá hạn chưa rà soát; số ca vi phạm chính sách dữ liệu đầu vào (`0` ca cho phép). |
| **2. Khi có đầu ra AI** | Áp dụng checklist 3 điểm cho L1 trước khi gửi: (a) Có trích dẫn tài liệu & ngày cập nhật không? (b) Bước hướng dẫn có khớp với phiên bản sản phẩm trong ticket không? (c) Có nội dung suy đoán ngoài tài liệu không? Nếu thiếu 1 trong 3 → **chặn, không dùng nháp AI**, chuyển sang đường lui thủ công. | Nhân viên L1 (người phê duyệt cuối) | Tỷ lệ đầu ra AI thô đạt cả 3 tiêu chí kiểm tra (`M1`). |
| **3. Sau khi dùng đầu ra** | QA lấy mẫu ngẫu nhiên **20% ticket có dùng Copilot/tuần**; thiết lập thẻ gắn cờ `AI-Sai-Nguon` ngay trên ticket để L1 báo lỗi trong 1 chạm; KB Owner xử lý đóng lỗi trong **48 giờ**. Nếu cùng một nhóm tài liệu lỗi lặp lại ≥ 3 lần/tuần → tạm tắt gợi ý AI cho chủ đề đó. | Trưởng nhóm Support & QA | Tỷ lệ ticket phải phản hồi lại/làm lại (`M4`) và thời gian đóng cờ lỗi tài liệu. |

---

## 5. Lộ trình 30–60–90 ngày

| Chặng | Việc phải xong | Phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Việc làm nếu không qua mốc |
|---|---|---|---|---|---|
| **0–30 ngày** *(Chuẩn bị & Baseline)* | Làm sạch nhãn hiệu lực kho tài liệu KB; ban hành mẫu prompt kèm trích dẫn cho `W1`/`W2` và checklist 3 điểm; đo baseline 14 ngày trước can thiệp. | KB Owner, Trưởng nhóm Support | Baseline `M1`–`M4` (mẫu ≥ 50 ticket hợp lệ/workflow), danh sách tài liệu hết hạn. | Đã có đủ baseline không bị thiếu trường; 100% L1 trong nhóm pilot nắm checklist 3 điểm và đường lui. | Gia hạn thêm 7 ngày làm sạch KB và đo lại baseline; **chưa mở pilot** nếu tỷ lệ tài liệu lỗi thời > 20%. |
| **31–60 ngày** *(Pilot kiểm soát)* | Chạy pilot trên 1 nhóm nhỏ L1 (3–5 người) cho `W1`, `W2`; QA kiểm mẫu 20%/tuần; thu thập cờ lỗi và sửa mẫu prompt/tài liệu hằng tuần. | Trưởng nhóm Support, QA, L1 pilot | Số liệu giữa kỳ `M1`–`M4` so với baseline; số cờ `AI-Sai-Nguon`; phản hồi thao tác từ L1. | `M1` ≥ 75%, `M2` = 0 ca lọt lỗi nghiêm trọng, `M4` giảm hoặc không xấu hơn baseline. | Thu hẹp phạm vi pilot về riêng `W2` (tóm tắt nội bộ ít rủi ro hơn `W1`), sửa KB/prompt trong 14 ngày rồi đo lại; nếu vẫn không đạt → **Dừng**. |
| **61–90 ngày** *(Đánh giá mở rộng)* | So sánh hiệu quả trước–sau trên cùng định nghĩa ca; chốt người vận hành dài hạn và quy trình bảo trì KB; quyết định nhân rộng toàn đội L1 hay giữ nguyên/dừng. | Trưởng nhóm Support, KB Owner | Toàn bộ bảng `M1`–`M4` kỳ 30 ngày cuối; báo cáo QA và thời gian xử lý trung vị. | Đạt toàn bộ ngưỡng Tiếp tục trong Khối B và có người chịu trách nhiệm bảo trì KB hàng tháng. | Không mở rộng toàn đội; chuyển về trạng thái **Sửa** hoặc **Dừng** theo luật quyết định. |

---

## 6. Khối B · Đo lường và quyết định

### 6.1. Bảng chỉ số đo lường

| Mã | Tên & Cấp chỉ số | Công thức & Đơn vị | Baseline | Target & Ngưỡng xấu | Dữ liệu đo (Cách tái kiểm) | Owner & Hành động khi xấu |
|---|---|---|---|---|---|---|
| **M1** | **Tỷ lệ nháp AI đạt checklist 3 điểm** *(Cấp sản phẩm)* | `(Số nháp AI ở W1/W2 đạt cả 3 tiêu chí kiểm tra / Tổng số nháp AI được tạo cho ticket hợp lệ) × 100%` | `Chưa đo` *(QA + L1 ghi nhận trên 50 ticket mẫu đầu trong 14 ngày đầu)* | **Target:** ≥ 75%<br>**Ngưỡng xấu:** < 60% | Bảng theo dõi QA mẫu + tick checklist trên ticket; tổng hợp hằng tuần. | **Owner:** KB Owner.<br>**Khi xấu:** Rà lại nguồn KB bị lỗi, tạm tắt gợi ý AI ở chủ đề hay sai, chỉnh mẫu prompt trong 7 ngày. |
| **M2** | **Tỷ lệ ca lọt lỗi nghiêm trọng ra ngoài** *(Cấp sản phẩm · Rủi ro)* | `(Số ticket gửi phản hồi sai sự thật/sai chính sách từ nháp AI / Tổng số ticket có dùng AI trong kỳ) × 100%` | `Chưa đo` *(QA rà 20% mẫu ngẫu nhiên + toàn bộ ticket bị người dùng khiếu nại)* | **Target:** 0% (chấp nhận tối đa ≤ 1%)<br>**Cảnh báo/Sửa:** > 1% đến 2%<br>**Ngưỡng Dừng:** > 2% hoặc có ≥ 1 sự cố bảo mật/PII | Log QA hằng tuần + danh sách ticket gắn cờ khiếu nại. | **Owner:** Trưởng nhóm Support.<br>**Khi cảnh báo:** tăng rà mẫu và sửa KB/prompt, chưa mở rộng. **Khi Dừng:** tắt AI cho `W1`, chuyển thủ công và kiểm điểm nguyên nhân. |
| **M3** | **Thời gian xử lý trung vị (W1, W2)** *(Cấp workflow)* | `Trung vị thời gian (phút) từ lúc L1 nhận ticket đến khi chuyển trạng thái Resolved (W1) hoặc Escalated (W2)` | `Chưa đo` *(Xuất timestamp từ hệ thống ticket trên ≥ 50 ca hợp lệ/workflow trong 14 ngày đầu)* | **Target:** Giảm ≥ 20% so với baseline<br>**Ngưỡng xấu:** Tăng > 10% so với baseline | Timestamp `Assigned_At` và `Resolved_At` / `Escalated_At` trên hệ thống ticket; tách riêng `W1`, `W2`. | **Owner:** Trưởng nhóm Support.<br>**Khi xấu:** Kiểm tra bước gây chậm (do AI dẫn nguồn khó đọc hay L1 phải sửa nhiều) để thu hẹp lại chỉ áp dụng `W2`. |
| **M4** | **Tỷ lệ ticket phải làm lại / phản hồi bổ sung** *(Cấp workflow · Chất lượng)* | `(Số ticket W1 bị mở lại trong 48h hoặc phiếu W2 bị L2 trả về do thiếu thông tin / Tổng số ticket W1+W2 hợp lệ) × 100%` | `Chưa đo` *(Đo cùng kỳ 14 ngày baseline trên hệ thống ticket)* | **Target:** Không tăng (≤ baseline) hoặc giảm ≥ 15%<br>**Ngưỡng xấu:** Tăng > 5 điểm % so với baseline | Trạng thái `Reopened` / `Returned_by_L2` trên hệ thống ticket, chốt số cuối mỗi tuần. | **Owner:** QA & Trưởng nhóm Support.<br>**Khi xấu:** Bắt buộc kiểm tra chéo 100% nháp AI trước khi gửi trong 1 tuần; nếu không giảm thì dừng pilot `W1`. |

### 6.2. Luật quyết định (Tiếp tục / Sửa / Dừng)

> **Nguyên tắc ưu tiên khi chỉ số trái chiều:** Ưu tiên **Chất lượng & Rủi ro (`M2`, `M4`)** cao hơn tốc độ (`M3`) và lượt dùng. Không mở rộng chỉ vì tốc độ tăng hoặc lượt mở AI cao nếu `M2` hoặc `M4` vi phạm ngưỡng xấu.

1. **DỪNG (Ưu tiên 1 — Điều kiện rủi ro/không hiệu quả):**
   - **Kích hoạt khi:** `M2 > 2%` hoặc xảy ra ≥ 1 sự cố lộ PII/sai chính sách nghiêm trọng; **hoặc** sau 2 vòng sửa (hết mốc 60 ngày) mà `M1 < 60%` và `M4` vẫn xấu hơn baseline > 5 điểm %.
   - **Hành động:** Tắt tính năng gợi ý phản hồi AI trên `W1`, chuyển toàn bộ L1 về quy trình thủ công chuẩn, lưu báo cáo nguyên nhân.
   - **Người thực hiện:** Trưởng nhóm Support (phê duyệt dừng) + KB Owner (khóa nguồn).
2. **SỬA (Ưu tiên 2 — Kết quả dưới mục tiêu hoặc chưa đủ bằng chứng):**
   - **Kích hoạt khi:** Hiện tại các chỉ số `M1`–`M4` còn ở trạng thái `Chưa đo`; **hoặc** trong pilot có `M1` từ 60%–74%, hoặc `M3` chưa giảm nhưng `M2` vẫn trong ngưỡng an toàn (≤ 1%).
   - **Hành động:** Chưa mở rộng toàn đội; tiến hành đo đủ baseline (0–30 ngày), bổ sung trích dẫn nguồn + checklist 3 điểm + dọn KB, thu hẹp pilot nếu cần rồi kiểm tra lại sau 14 ngày.
   - **Người thực hiện:** KB Owner & QA.
3. **TIẾP TỤC / MỞ RỘNG (Ưu tiên 3 — Chỉ kích hoạt khi đủ bằng chứng):**
   - **Kích hoạt khi:** Đã đo đủ baseline và chạy pilot tối thiểu 30 ngày đạt đồng thời: `M1 ≥ 75%`, `M2 ≤ 1%`, `M3` giảm ≥ 20% và `M4` không xấu hơn baseline.
   - **Hành động:** Mở rộng từ nhóm pilot sang toàn bộ L1 cho `W1`, `W2` và xem xét thử nghiệm `W3` ở chu kỳ tiếp theo.
   - **Người thực hiện:** Trưởng nhóm Support.
