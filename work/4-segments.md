# Chặng 4 · Phân nhóm, pro user, trả lời sếp

## Định nghĩa nhóm

| Nhóm | Định nghĩa (tính được) | Số người | % trên người hoạt động |
|---|---|---|---|
| Học chủ động (pro user) | Hoạt động trên `>= 3` ngày lịch (`active_days >= 3`) **và** có ít nhất một tín hiệu chủ động thực chất: `>= 3` tin chat tự do (`chat_free >= 3`), hoặc có trả lời lượt AI (`chat_reply >= 1`), hoặc có bản ghi/nhận xét trong Sổ hiểu bài (`nb_07_entries >= 1` hoặc `nb_review_08 >= 1`) | 99 | 14,49% |
| Học đều | Hoạt động trên `>= 2` ngày lịch (`active_days >= 2`) nhưng không thuộc nhóm `Học chủ động (pro user)` | 319 | 46,71% |
| Ghé qua | Chỉ có dấu vết trên `1` ngày lịch (`active_days == 1`) và không thuộc nhóm `Học chủ động (pro user)` | 265 | 38,80% |

Đã kiểm nhóm pro user không lẫn tài khoản test, UAT, nội bộ: cách kiểm và kết quả.
- Cách kiểm: đối chiếu toàn bộ `ma_hv` của nhóm `Học chủ động (pro user)` (99 người) với `01_learners.csv` (`nhom_lop`, `khoa`) và hành vi nhắn tin/xem video trước khi chọn 4 pro user đi sâu.
- Kết quả: đã loại 3 tài khoản đang hoạt động của nhóm `nhom_lop == 'dev'` (`HV11B9E8`, `HV3A97C8`, `HVE51EB5`) từ trước, còn lại đều thuộc nhóm lớp học viên (`AI20K Level 3-4`, `3A`, `3B`, v.v.); 4 pro user được chọn (`HVFE6ABE`, `HV2CCF09`, `HV365409`, `HV29842F`) đều thuộc `AI20K Level 3-4` và có hành vi học tập dài ngày/nhiều module.

## So sánh ba tính năng giữa các nhóm

| Nhóm | Video (số video xem hết…) | Trợ giảng AI (tin tự viết, trả lời bạn học AI…) | Sổ hiểu bài |
|---|---|---|---|
| Học chủ động (pro user) (`n = 99`) | Trung bình **10,41** video xem hết (`>= 90%` đoạn không trùng lặp / người); **76,77%** có ít nhất 1 video xem hết | Trung bình **9,78** tin chat tự viết / người và **1,80** lượt `reply` / người | **42,42%** có thao tác sổ (file `08`); trung bình **0,81** bản ghi ý viết (file `07`) / người |
| Học đều (`n = 319`) | Trung bình **3,07** video xem hết / người; **34,80%** có ít nhất 1 video xem hết | Trung bình **0,57** tin chat tự viết / người và **0,03** lượt `reply` / người | **18,18%** có thao tác sổ (file `08`); trung bình **0,05** bản ghi ý viết (file `07`) / người |
| Ghé qua (`n = 265`) | Trung bình **0,08** video xem hết / người; **3,77%** có ít nhất 1 video xem hết | Trung bình **1,52** tin chat tự viết / người và **0,08** lượt `reply` / người | **5,66%** có thao tác sổ (file `08`); trung bình **0,03** bản ghi ý viết (file `07`) / người |

## Chân dung 4 pro user (mỗi người đọc 2)

| Mã | Học lúc nào, bao lâu một lần | Hỏi gì, ở đâu | Nhãn A của các tin (bao nhiêu tin mỗi mức) | Sâu thật hay chỉ nhắn nhiều | Dùng AI để hiểu hay để lấy đáp án | Chấm 5 câu trả lời của AI | Người đọc |
|---|---|---|---|---|---|---|---|
| `HVFE6ABE` | Hoạt động 15 ngày (chat từ 10/11 đến 24/11/2026), nhịp đều qua nhiều buổi/module | Hỏi cơ chế vấn đề gốc rễ, xin ví dụ thực tế và bấm nút giải thích đoạn bài giảng/câu sai (`T00830`–`T00834`) | `bam_nut`: 28, `tu_hoi`: 14, `neu_y_rieng`: 6, `hoi_sau`: 2, `dap_ngan`: 1 (tổng 51) | **Sâu thật**: có chuỗi hỏi nối tiếp (`hoi_sau`), nêu giả định/ví dụ riêng (`neu_y_rieng`) và viết 19 bản ghi sổ | Chủ yếu để **hiểu** sâu và gắn ví dụ thực tế (dù có dùng nút khi gặp đoạn mới) | 5 câu đầu bám sát ý bài, nhưng các câu hỏi ví dụ tình huống ngoài bài giảng (`T00832`–`T00834`) bị báo thiếu căn cứ vì bài chưa có ví dụ đó | Dũng (làm độc lập) |
| `HV2CCF09` | Hoạt động 5 ngày (chat tập trung 11/11–15/11/2026), nhịp ngắn ngày nhưng mật độ trao đổi cao | Thảo luận cơ chế agent, vòng lặp, trạng thái không tra được dữ liệu và đối chiếu đáp án/lựa chọn (`T00978`–`T00983`) | `tu_hoi`: 17, `neu_y_rieng`: 15, `dap_ngan`: 4, `hoi_sau`: 2 (tổng 38, 0 tin bấm nút) | **Sâu thật**: 100% tin tự gõ, nhiều tin nêu lập luận/nhận định riêng (`neu_y_rieng`) và phản hồi trao đổi | Vừa **kiểm tra đáp án/lựa chọn** vừa **đối chiếu cách hiểu** cơ chế vận hành của agent | Các câu trả lời chỉ ra đúng lỗi chọn nhầm hoặc phần thiếu ý (như phần quan sát) và giải thích khá rõ mạch | Dũng (làm độc lập) |
| `HV365409` | Hoạt động 17 ngày (chat từ 09/11 đến 29/11/2026), duy trì đều dài ngày nhất trong 4 người | Hỏi định nghĩa khái niệm (`workflow`, `kappa`), xin ví dụ theo từng trường hợp (`T00774`, `T01221`, `T01312`, `T01313`) | `tu_hoi`: 14, `bam_nut`: 1, `neu_y_rieng`: 1 (tổng 16) | **Sâu thật**: không nhắn tràn lan nhưng duy trì 17 ngày, xem trọn 79 video và hỏi xin ví dụ phân loại trường hợp | Chủ yếu để **hiểu** khái niệm và cụ thể hóa thành tình huống/ví dụ rõ ràng | Trả lời ngắn gọn, bám khái niệm (`workflow`, `kappa`), nhưng ở câu xin ví dụ đa tình huống (`T01221`) nêu rõ giới hạn nội dung bài | Dũng (làm độc lập) |
| `HV29842F` | Hoạt động 6 ngày (chat ngày 26/11/2026), tập trung mạnh vào viết ý trong Sổ hiểu bài | Hỏi khái niệm 3 loại lỗi của hệ thống xác suất (`T01905`) kết hợp hoàn thiện 14 bản ghi ý trong Sổ hiểu bài | `tu_hoi`: 1 (tổng 1 tin chat; 41 thao tác sổ, 14 bản ghi ở file `07`) | **Sâu theo hướng tự diễn đạt**: ít chat nhưng đầu tư viết lại ý chính nhiều lần trong Sổ hiểu bài | Dùng Sổ hiểu bài để tự tổng hợp kiến thức và dùng AI khi cần làm rõ một khái niệm cụ thể | Câu trả lời `T01905` liệt kê đúng 3 loại lỗi (dao động, hành vi trôi, lỗi lập luận), rõ ràng và đúng trọng tâm | Dũng (làm độc lập) |

## So với số đông
Khác với số đông `Học đều` (trung bình **3,07** video xem hết, **0,57** tin chat tự viết/người, **0,05** bản ghi sổ/người) và `Ghé qua` (trung bình **0,08** video xem hết, **1,52** tin chat tự viết/người), nhóm pro user kết hợp **quay lại nhiều ngày** với **chủ động tạo nội dung/trao đổi** (tự viết câu hỏi có ngữ cảnh, phản hồi lại lượt AI hoặc viết lại ý chính trong sổ). Những hành vi như chủ động xin ví dụ phân loại tình huống (`T01221`), nêu giả định/ví dụ riêng (`T00832`, `T00981`) hay tự diễn đạt ý chính trong sổ hoàn toàn có thể **thiết kế gợi ý trong sản phẩm** để kéo nhóm `Học đều` lên mức chủ động hơn.

## Insight (mỗi insight có ít nhất 2 mã tin từ 2 người khác nhau)
1. **Người học chủ động không chỉ hỏi định nghĩa mà chủ động đặt câu hỏi nối tiếp/xin ví dụ để kiểm chứng cơ chế thực tế:** Cả `HVFE6ABE` (`T00830`, `T00831`) và `HV2CCF09` (`T00978`, `T00983`) đều có chuỗi câu hỏi bám sát cách hệ thống vận hành và nối tiếp mạch trao đổi trước đó, giúp họ chuyển từ nhận thông tin sang kiểm tra logic. *Đề xuất cho sản phẩm:* Thêm nút gợi ý nhanh *"Xin ví dụ thực tế / tình huống dễ nhầm"* ngay dưới câu trả lời của Snoop khi người học đang xem bài hoặc làm câu hỏi.
2. **Khi người học hỏi các tình huống/ví dụ mở rộng nằm ngoài ví dụ mẫu có sẵn trong bài, AI dễ trả lời thiếu ví dụ minh họa cụ thể:** Cả `HVFE6ABE` (`T00832`, `T00833`) và `HV365409` (`T01221`) đều gặp tình huống yêu cầu ví dụ/trường hợp cụ thể mà câu trả lời phải dừng ở mức nêu giới hạn tài liệu bài giảng. *Đề xuất cho sản phẩm:* Bổ sung ngân hàng ví dụ tình huống ngắn gọn cho từng khái niệm cốt lõi để trợ giảng AI có thêm ngữ liệu minh họa khi người học đào sâu.

**Đề xuất cho sản phẩm:** Gắn một bước gợi ý *"Viết 1 câu tóm tắt bằng lời bạn"* hoặc *"Thử 1 tình huống áp dụng"* sau khi người học vừa xem xong video hoặc vừa đọc xong lời giải thích của trợ giảng AI, nhằm kéo nhóm `Học đều` (319 người) sang nhóm chủ động mà không tăng gánh nặng thao tác.

**Sự kiện còn thiếu:** Chưa có sự kiện ghi nhận **kết quả trả lời câu hỏi/bài tập ngay sau khi người học hỏi AI hoặc viết Sổ hiểu bài**, cũng như chưa có dấu vết phân biệt người học **đọc kỹ/nghe lại mốc giây Snoop gợi ý** với người đóng khung chat ngay.

## Trả lời sếp (Bước 3)

**Câu hỏi:** Sản phẩm có đang giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?

**Kết luận** (Có / Không / Chưa đủ chứng cứ): **Có** — sản phẩm đang giúp một bộ phận rõ rệt người học duy trì nhịp học và tiếp thu nội dung trước buổi lớp, và tính năng AI đáng đầu tư tiếp, nhưng hiệu quả hiện mới tập trung mạnh ở nhóm chủ động (99 / 683 người) trong khi độ phủ tự diễn đạt qua Sổ hiểu bài còn thấp.

| Con số chứng minh | Định nghĩa | Mẫu số |
|---|---|---|
| 33,97% (197 người) | Tỷ lệ người học video đạt `>= 90%` độ phủ đoạn xem không trùng lặp trên ít nhất 1 video | 580 người học có log xem video sạch |
| 43,48% (297 người) | Tỷ lệ người học hoạt động sạch có phát sinh ít nhất 1 tin nhắn với Trợ giảng AI (`05_tutor_chat.csv`) | 683 người học hoạt động sạch |
| 8,52% (27 người) | Tỷ lệ người học hoạt động từ ngày ra mắt 17/11/2026 có bản viết/nhận xét trong Sổ hiểu bài | 317 người học hoạt động từ 17/11/2026 |

**Một đề xuất cho đội sản phẩm:** Ưu tiên đầu tư cải tiến trợ giảng AI và Sổ hiểu bài theo hướng **chủ động gợi mở câu hỏi kiểm tra hiểu bài/ví dụ thực tế** (đặc biệt cho nhóm `Học đều` — 319 người đang quay lại đều nhưng ít tương tác sâu), đồng thời giám sát tỷ lệ `video_ended` xem thiếu đoạn (`4,85%`, 96 / 1.981 cặp).

**Một điều tracking còn thiếu:** Thiếu sự kiện nối **lượt tương tác AI / Sổ hiểu bài với mức độ trả lời đúng câu hỏi/bài tập sau đó**, khiến ta mới thấy hành vi học và tương tác nhiều hơn ở nhóm chủ động chứ chưa đo trực tiếp được mức độ cải thiện điểm/độ hiểu bài trước giờ lên lớp.
```[cite: 1, 3, 10, 14, 19, 20]