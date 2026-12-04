# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| #   | Metric                                          | Định nghĩa                                                                                                                                                              | Tính từ file và cột nào                                                                                                                                                          | Output hay outcome            | Vì sao chọn                                                                                         |
| --- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| 1   | Tỷ lệ hoàn thành video của người học video      | Tỷ lệ người học có ít nhất 1 cặp `(ma_hv, video)` đạt độ phủ đoạn xem không trùng lặp >= 90% độ dài video, chia cho tổng số người học có log xem video (580 người sạch) | `04_video_events.csv` (`ma_hv`, `video`, `su_kien`, `cac_doan_da_xem`), `03_videos.csv` (`video`, `do_dai_giay`)                                                                 | Outcome                       | Phản ánh mức đi qua nội dung bài giảng thực chất, tránh tính ảo do tua hoặc xem lại trùng đoạn      |
| 2   | Tỷ lệ người học dùng Trợ giảng AI               | Tỷ lệ người học sạch có ít nhất 1 tin nhắn trong `05_tutor_chat.csv`, chia cho tổng người học hoạt động sạch (683 người)                                                | `05_tutor_chat.csv` (`ma_hv`, `ma_tin`, `kieu`, `cau_hoc_vien_viet`)                                                                                                             | Output / Engagement           | Đo mức độ chạm tới tính năng hỏi đáp AI, cần đi kèm phân tách tin tự viết vs bấm nút                |
| 3   | Tỷ lệ người học chủ động Sổ hiểu bài (từ 17/11) | Tỷ lệ người học có ít nhất 1 bản viết/nhận xét trong Sổ hiểu bài, chia cho số người học hoạt động từ ngày 17/11/2026 (317 người sạch)                                   | `07_notebook_entries.csv` (`ma_hv`, `hoc_vien_viet`, `snoop_nhan_xet`), `08_notebook_events.csv` (`ma_hv`, `su_kien`, `thoi_diem_vn`)                                            | Outcome                       | Gắn với core action tự diễn đạt lại ý chính; chia đúng mẫu số người hoạt động sau ngày ra mắt 17/11 |
| 4   | Tỷ lệ quay lại nhiều ngày (Retention)           | Tỷ lệ người học sạch hoạt động trên >= 2 ngày lịch khác nhau trong toàn bộ log, chia cho 683 người học hoạt động sạch                                                   | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv`, `06_ai_classmate_messages.csv`, `07_notebook_entries.csv`, `08_notebook_events.csv` (`ma_hv`, `thoi_diem_vn`) | Outcome                       | Phản ánh thói quen quay lại qua nhiều ngày/đợt học thay vì chỉ một lần ghé qua                      |
| 5   | Tỷ lệ người học video có hỏi AI                 | Tỷ lệ người học xem video (580 người sạch) có phát sinh ít nhất 1 tin nhắn trong `05_tutor_chat.csv`                                                                    | `04_video_events.csv` (`ma_hv`), `05_tutor_chat.csv` (`ma_hv`, `ma_tin`)                                                                                                         | Early indicator               | Chỉ báo sớm cho thấy người học chuyển từ xem thụ động sang chủ động giải đáp chỗ vướng khi học      |
| 6   | Tỷ lệ `video_ended` xem chưa đủ 85% (Guardrail) | Tỷ lệ cặp `(ma_hv, video)` có sự kiện `video_ended` nhưng tổng thời lượng xem không trùng lặp < 85% độ dài video, chia cho tổng cặp có `video_ended` (1.981 cặp sạch)   | `04_video_events.csv` (`ma_hv`, `video`, `su_kien`, `cac_doan_da_xem`), `03_videos.csv` (`video`, `do_dai_giay`)                                                                 | Chỉ số canh chừng (Guardrail) | Cảnh báo hiện tượng đạt sự kiện kết thúc video nhưng bỏ qua phần lớn nội dung do tua nhảy           |

**Activation:** `video_opened` hoặc `so_hieu_bai_opened` hoặc tin hỏi đầu tiên trong `05_tutor_chat.csv` (mốc bắt đầu dùng thật) · đạt >= 80% độ phủ đoạn video hoặc có >= 1 tin hỏi/trả lời thực chất hoặc có >= 1 lần nhận xét/viết trong Sổ hiểu bài · trong vòng 7 ngày kể từ lần chạm đầu tiên.

**Retention (6 thành phần):**

1. Ai: Người học có dấu vết hoạt động trên hệ thống sau khi lọc nhóm `nhom_lop == 'dev'` (còn 683 người học hoạt động sạch từ 686 tài khoản có log trong tổng 2.115 tài khoản của `01_learners.csv`).
2. Mốc bắt đầu: Ngày đầu tiên người học phát sinh dấu vết hành vi trong log (từ 16/09/2026 đến 30/11/2026).
3. Hành vi tính là quay lại: Có ít nhất 1 dấu vết hoạt động trên một ngày lịch (`YYYY-MM-DD`) khác với ngày đầu tiên.
4. Nhịp: Theo ngày/đợt hoạt động thực tế trong log, đối chiếu với nhịp theo buổi/chặng học đã kết luận ở Chặng 1.
5. Kỳ đo: Quay lại từ kỳ 1 trở đi (tức đạt >= 2 ngày hoạt động khác nhau trong toàn kỳ dữ liệu).
6. Mẫu số: Tổng số người học hoạt động sạch trong cùng nhóm/khoảng thời gian (683 người ở toàn kỳ; 317 người khi xét riêng nhóm hoạt động từ 17/11/2026).

**North Star:** Tỷ lệ người học có ít nhất một hành vi học sâu hoàn tất (xem >= 90% đoạn không trùng lặp của một video hoặc viết/nhận xét trong Sổ hiểu bài) trên nhóm người học hoạt động sạch · **Chỉ báo sớm:** Tỷ lệ người học xem video có tương tác hỏi/trả lời với Trợ giảng AI (`217 / 580 = 37,41%`) · **Chỉ số canh chừng:** Tỷ lệ cặp `(ma_hv, video)` ghi `video_ended` nhưng độ phủ đoạn xem không trùng lặp < 85% (`96 / 1.981 = 4,85%`).

## Ba giả thuyết

1. Người học có tương tác chat với Trợ giảng AI thì quay lại trên nhiều ngày hơn người học không chat, vì việc hỏi đáp giúp giải tỏa vướng mắc và duy trì nhịp học.
2. Người học có dùng câu gợi ý bấm nút (`giải thích giúp mình đoạn này trong bài giảng:` / `Vì sao mình chọn sai câu này?`) thì có tỷ lệ hoàn thành video cao hơn nhóm chỉ gõ câu hỏi tự do, vì câu hỏi gắn thẳng với đoạn/câu hỏi đang gặp.
3. Người học có chạm tới Sổ hiểu bài thì tỷ lệ quay lại >= 2 ngày cao hơn nhóm không dùng Sổ hiểu bài, vì tự diễn đạt lại ý chính củng cố ghi nhớ và tạo lý do ôn lại.

## Lọc tài khoản (Bước 2)

Từ `01_learners.csv` (2.115 tài khoản; 686 tài khoản có log, 1.429 tài khoản không có log), lọc bỏ nhóm `nhom_lop == 'dev'` (gồm 5 tài khoản, trong đó có **3** tài khoản phát sinh log hoạt động là `HV11B9E8`, `HV3A97C8`, `HVE51EB5`), giữ lại **683** người học hoạt động sạch (giữ nhóm `(không ghi)` vì có 9 tài khoản hoạt động thật). Tỷ lệ người học có chat AI đổi từ **299 / 686 (43,59%)** thành **297 / 683 (43,48%)** (tách riêng tin không bấm nút: **267 / 683 = 39,09%**); hoàn thành video (>= 90% đoạn không trùng lặp) ở mức **197 / 580 người học video (33,97%)**; quay lại >= 2 ngày ở mức **418 / 683 (61,20%)**.

## Năm ngã rẽ (Bước 3)

| #   | Ngã rẽ                                            | Phương án chọn                                                                                                                       | Số                                                             | Phương án bỏ                                                                              | Số                                                             | Vì sao chọn                                                                                                  |
| --- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| N1  | Lọc tài khoản                                     | Lọc bỏ `nhom_lop == 'dev'` (3 tài khoản có log), giữ 683 người                                                                       | 297 / 683 người chat (43,48%)                                  | Giữ toàn bộ 686 người có log                                                              | 299 / 686 người chat (43,59%)                                  | `dev` là nhóm kỹ thuật/phát triển, lọc đi giúp phản ánh đúng hành vi người học                               |
| N2  | Ai là người hoạt động, trong khoảng thời gian nào | Tính mọi người học không thuộc `dev` có dấu vết ở bất kỳ file log nào (`02..08`) trong toàn kỳ                                       | 683 người hoạt động (toàn kỳ); 317 người từ 17/11/2026         | Chỉ tính người có mặt trong giai đoạn giao nhau từ 07/10/2026 khi các file 02–06 cùng ghi | 595 người hoạt động từ 07/10/2026                              | Giữ đủ dữ liệu từng giai đoạn và khớp mẫu số theo đúng khung thời gian của từng metric                       |
| N3  | Thế nào là xem hết (và một lượt xem là gì)        | Trên mỗi cặp `(ma_hv, video)` có độ dài hợp lệ (3.726 cặp), gộp các đoạn `cac_doan_da_xem` (bỏ trùng) đạt >= 90% `do_dai_giay`       | 2.033 / 3.726 cặp (54,56%); 197 / 580 người học video (33,97%) | Đếm theo sự kiện `video_ended > 0` của cặp `(ma_hv, video)`                               | 1.981 / 3.726 cặp (53,17%); 212 / 580 người học video (36,55%) | Gộp đoạn không trùng phản ánh đúng phần nội dung đã xem thay vì dựa vào `video_ended` có thể sinh ra khi tua |
| N4  | Ai dùng Sổ hiểu bài, mẫu số                       | Tính người có viết/nhận xét trong Sổ hiểu bài (`07` hoặc `so_hieu_bai_reviewed` ở `08`), chia cho người hoạt động từ ngày 17/11/2026 | 27 / 317 người (8,52%)                                         | Tính người chỉ mở tab `so_hieu_bai_opened`, chia cho toàn bộ 683 người hoạt động          | 115 / 683 người (16,84%)                                       | Phản ánh đúng hành vi tự diễn đạt lại ý chính và chia đúng tập người có cơ hội dùng sau ngày sổ ra mắt       |
| N5  | Thế nào là quay lại                               | Đếm người học hoạt động trên >= 2 ngày lịch khác nhau trong log                                                                      | 418 / 683 người (61,20%)                                       | Đếm người học có >= 2 lần `session_started` trong `02_app_sessions.csv`                   | 331 / 683 người (48,46%)                                       | Đếm ngày lịch hoạt động ít phụ thuộc vào sự thiếu vắng `session_started` ở một số phiên/thời điểm đầu        |

## Kiểm tay 10 cặp người × video (Bước 4)

Khớp **9 / 10** (nếu xét theo ngưỡng >= 90% đoạn xem không trùng lặp trên mẫu ngẫu nhiên 10 cặp: 6 cặp đạt >= 90% đều khớp, 3 cặp đạt 0%–22,6% đều khớp; riêng 1 cặp `HV5BDF9D` × `d04-r3-v02` có độ phủ không trùng lặp `181,9s / 188,3s = 96,6%` nhưng `video_ended = 0` do dừng ở `181,9s` và tua lặp đoạn `0-8,5s; 26,2-181,9s`, tổng thời lượng phát thô `346,1s`). Những trường hợp lệch/đặc biệt chủ yếu do tua lặp đoạn (`HV5BDF9D`, `HVC0DB03`, `HVFA75C6`) hoặc tua nhảy đoạn (`HV5A3449` tua từ `5,5s -> 131,7s` nhưng vẫn ghi `video_ended` ở `276,8s`, chỉ xem không trùng lặp `62,5s / 22,6%`).

## Đối chiếu với AI (Bước 4)

**Câu hỏi 1:** "Bao nhiêu % người học xem hết video?"

- Câu trả lời của AI (dán nguyên):
  > Dựa trên dữ liệu từ 4 file CSV, tổng số người học là 2.115 người.
  > Câu 1: Người học xem hết video10,12%
  > 214 / 2.115 người
  > Câu 1: Bao nhiêu % người học xem hết video?
  >
  > - Tổng số người học: 2.115.
  > - Số người học có ít nhất một sự kiện video_ended: 214.
  > - Công thức: (214 / 2.115) × 100 = 10,12%.
  >   Lưu ý: Tôi tính theo mã học viên duy nhất, không tính trùng lượt xem hoặc lượt chat. Câu 1 được hiểu là người học có sự kiện kết thúc ít nhất một video, không phải xem hết toàn bộ video của khóa học hay đảm bảo đã xem đủ 100% thời lượng.
  >   Nếu chỉ tính trên 594 người từng mở video thì tỷ lệ có sự kiện xem hết video là 36,03%.
- Số của chúng tôi: **33,97%** người học video (**197 / 580** người học có log xem video sạch đạt >= 90% độ phủ đoạn không trùng lặp trên ít nhất 1 video; hoặc **54,56%** tính theo cặp `(ma_hv, video)` đạt >= 90% là **2.033 / 3.726** cặp).
- Khác ở đâu, vì sao, bên nào đúng hơn theo tiêu chí nào:
  1. **Lọc tài khoản `dev`:** AI dùng số thô chưa lọc nhóm `nhom_lop == 'dev'` (214 / 594 người video), trong khi sau khi lọc `dev` còn 580 người học video sạch (và 212 người có `video_ended`).
  2. **Định nghĩa "xem hết":** AI đếm theo sự kiện `video_ended` (chính AI cũng lưu ý cách này không đảm bảo đã xem đủ thời lượng). Trong dữ liệu sạch có tới **96 / 1.981 cặp (4,85%)** ghi `video_ended` nhưng tổng đoạn không trùng lặp `< 85%` do tua nhảy đoạn. Cách của chúng tôi (gộp các đoạn trong `cac_doan_da_xem`, bỏ trùng và lấy ngưỡng >= 90% `do_dai_giay`) đúng hơn theo tiêu chí đo mức độ tiếp thu nội dung bài giảng thật.
  3. **Mẫu số:** Con số chính của AI (10,12%) chia cho toàn bộ **2.115** tài khoản (gồm cả 1.429 tài khoản chưa từng mở app), làm loãng tỷ lệ sử dụng thực tế; ngay cả ở con số phụ 36,03% của AI cũng chưa loại tài khoản `dev`.

**Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"

- Câu trả lời của AI:
  > Câu 2: Người học dùng trợ giảng AI14,14%
  > 299 / 2.115 người
  > Câu 2: Bao nhiêu % người học dùng trợ giảng AI?
  >
  > - Tổng số người học: 2.115.
  > - Số người học sử dụng trợ giảng AI: 299.
  > - Công thức: (299 / 2.115) × 100 = 14,14%.
- Số của chúng tôi: **43,48%** (**297 / 683** người học hoạt động sạch có tin nhắn trong `05_tutor_chat.csv`; nếu tách riêng người có tin tự viết không phải bấm nút gợi ý là **267 / 683 = 39,09%**).
- Khác ở đâu, vì sao:
  1. **Mẫu số:** AI chia **299** cho toàn bộ **2.115** tài khoản nhập danh sách (ra **14,14%**), trong khi **1.429** tài khoản chưa từng phát sinh bất kỳ dấu vết nào trên hệ thống; chia trên **683** người học hoạt động sạch phản ánh đúng tỷ lệ chấp nhận tính năng AI của người thực sự vào học.
  2. **Lọc `dev` & phân tách tin bấm nút:** AI chưa loại **2** tài khoản `dev` có chat (`HV11B9E8`, `HV3A97C8`) và chưa tách nhóm người chỉ dùng nút gợi ý tự điền (`30` người chỉ bấm nút, `267` người có viết tin tự do).

**Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"

- Câu trả lời của AI: _[Dán nguyên văn câu trả lời của công cụ AI khi Dũng hỏi câu này]_
- Số của chúng tôi: **43,48%** (**297 / 683** người học hoạt động sạch có tin nhắn trong `05_tutor_chat.csv`; tách riêng tin không bấm nút là **267 / 683 = 39,09%**).
- Khác ở đâu, vì sao: Khác biệt (nếu có) đến từ việc có lọc `nhom_lop == 'dev'` hay không, có tách tin bấm nút khỏi tin tự viết hay không, và mẫu số là toàn bộ 2.115 tài khoản, 686 người có log, hay 683 người hoạt động sạch.

## Dashboard (Bước 5)

**Ảnh dashboard:** `dashboard/dashboard.png` · **Nguồn:** Bản vẽ Python `dashboard_stage2.png` (chuyển sang `work/dashboard/dashboard.png` khi nộp)

### A. Tổng quan (tối đa 6 thẻ)

| Thẻ                        | Con số | Định nghĩa                                                                        | Mẫu số                                | Output hay outcome |
| -------------------------- | ------ | --------------------------------------------------------------------------------- | ------------------------------------- | ------------------ |
| 1. Hoàn thành video        | 33,97% | Tỷ lệ người học video đạt >= 90% độ phủ đoạn không trùng lặp trên ít nhất 1 video | 580 người học có log video sạch       | Outcome            |
| 2. Dùng Trợ giảng AI       | 43,48% | Tỷ lệ người học hoạt động sạch có phát sinh tin nhắn trong `05_tutor_chat.csv`    | 683 người học hoạt động sạch          | Output             |
| 3. Sổ hiểu bài (từ 17/11)  | 8,52%  | Tỷ lệ người học có bản viết/nhận xét trong Sổ hiểu bài                            | 317 người học hoạt động từ 17/11/2026 | Outcome            |
| 4. Quay lại >= 2 ngày      | 61,20% | Tỷ lệ người học hoạt động trên >= 2 ngày lịch khác nhau                           | 683 người học hoạt động sạch          | Outcome            |
| 5. Người học video hỏi AI  | 37,41% | Tỷ lệ người học video có phát sinh tin nhắn trong `05_tutor_chat.csv`             | 580 người học có log video sạch       | Early indicator    |
| 6. `video_ended` xem < 85% | 4,85%  | Tỷ lệ cặp có `video_ended` nhưng tổng đoạn không trùng lặp < 85% độ dài video     | 1.981 cặp có `video_ended` sạch       | Chỉ số canh chừng  |

### B. Theo tính năng

- **Video:** Trên 3.726 cặp `(ma_hv, video)` sạch có độ dài hợp lệ, mức chạm ngưỡng độ dài giảm dần từ >= 25% (**2.567 cặp, 68,90%**), >= 50% (**2.404 cặp, 64,52%**), >= 75% (**2.274 cặp, 61,03%**), >= 90% (**2.184 cặp, 58,61%**) tới chạm 100% (**1.976 cặp, 53,03%**).
- **Trợ giảng AI:** Tổng 2.043 tin nhắn sạch trong `05_tutor_chat.csv` (loại `dev`), phân theo kiểu/kênh và vị trí video (`vi_tri_trong_video_giay`), tách rõ câu bấm nút tự điền và câu hỏi/trao đổi tự do.
- **Sổ hiểu bài:** Từ ngày ra mắt 17/11/2026 đến 30/11/2026 có **741** sự kiện sạch trong `08_notebook_events.csv` (115 người có thao tác sổ, 27 người có viết/nhận xét với tổng **103** bản ghi sạch ở `07_notebook_entries.csv`), dồn cao điểm mạnh nhất vào ngày **27/11/2026** (**205** sự kiện, **45** người dùng, **9** người có lượt nhận xét).

### C. Phân nhóm người dùng (điền ở Chặng 4)

Sẽ hoàn thiện đầy đủ sau khi phân nhóm theo mức chủ động và phân tích 4 pro user ở Chặng 4.

### Ba insight

| #   | Điều thấy (có số)                                                                                                                                                                                                               | Vì sao có thể như vậy                                                                                                                          | Nên làm gì hoặc kiểm gì tiếp                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1   | Người học có chat với Trợ giảng AI (`n = 297`) hoạt động trung bình nhiều ngày hơn nhóm không chat (`n = 386`), và có **37,41%** người học video có phát sinh tin chat AI                                                       | Khi gặp chỗ khó hiểu trong bài, hỏi AI giúp giải quyết vướng mắc ngay lập tức thay vì bỏ dở, từ đó tăng khả năng quay lại ở các ngày tiếp theo | Kiểm thêm ở Chặng 4 xem nhóm chat nhiều có thực sự hiểu sâu hơn hay chỉ hỏi dồn khi kẹt bài             |
| 2   | Trong `05_tutor_chat.csv`, câu hỏi mẫu do bấm nút tự điền chiếm tỷ trọng đáng kể và **96 / 1.981 cặp (4,85%)** có `video_ended` nhưng xem không trùng lặp < 85%                                                                 | Người học tận dụng thao tác nhanh trên giao diện (bấm nút giải thích/câu sai) và đôi khi tua nhảy qua đoạn video                               | Theo dõi chặt chỉ số canh chừng `video_ended` < 85% và kiểm tra chất lượng câu trả lời của AI ở Chặng 3 |
| 3   | Sổ hiểu bài sau khi ra mắt ngày 17/11/2026 thu hút **115** người có thao tác (741 sự kiện) nhưng mới có **27 / 317 người** hoạt động cùng giai đoạn viết/nhận xét (**8,52%**), với đỉnh **205 sự kiện** vào ngày **27/11/2026** | Tính năng mới ra mắt nên độ phủ ban đầu còn nhỏ và tập trung theo đợt giao bài/nhắc học (như ngày 27/11)                                       | Kiểm tra rào cản thao tác viết lại ý chính và so sánh mức độ quay lại của nhóm dùng Sổ hiểu bài         |

Giả thuyết ở Bước 1 được kiểm: **Cả 3 giả thuyết đều có tín hiệu ủng hộ bước đầu trên dữ liệu hiện tại**, nhưng cần kiểm sâu hơn ở Chặng 3 và Chặng 4 (đặc biệt để phân biệt mức độ chủ động thực chất giữa câu hỏi tự viết và câu bấm nút, cũng như tránh nhầm tương quan quay lại với tự chọn lọc của người học chăm chỉ).
