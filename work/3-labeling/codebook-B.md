# Bộ nhãn B · Người học cần gì khi nhắn AI

Cách lấy 50 tin (đã lọc gì, chọn ngẫu nhiên thế nào): Lọc bỏ 3 tài khoản thuộc nhóm `nhom_lop == 'dev'` có log (`HV11B9E8`, `HV3A97C8`, `HVE51EB5`), giữ 2.079 tin nhắn sạch trong `05_tutor_chat.csv`, rồi lấy mẫu ngẫu nhiên 50 tin với hạt giống `random_state=42` để đọc và tổng hợp nhu cầu.

| Nhãn | Định nghĩa (1 câu) | Ví dụ 1 (mã tin) | Ví dụ 2 (mã tin) | Dễ nhầm với nhãn nào, phân biệt thế nào |
|---|---|---|---|---|
| `hieu_khai_niem` | Người học hỏi hoặc trao đổi để hiểu bản chất, cơ chế, cách hoạt động hay cách dùng của một khái niệm/kỹ thuật | `T00739` | `T01384` | Dễ nhầm với `dinh_vi_noi_dung`; phân biệt ở chỗ `hieu_khai_niem` hỏi về ý nghĩa/cơ chế, còn `dinh_vi_noi_dung` hỏi vị trí/mốc giây/đoạn cụ thể |
| `ho_tro_lam_bai` | Người học tìm sự hỗ trợ khi làm câu hỏi trắc nghiệm, bài tập hoặc bước thực hành/lượt bài | `T02139` | `T01495` | Dễ nhầm với `hieu_khai_niem`; phân biệt ở chỗ tin gắn trực tiếp với câu hỏi/bài làm hoặc lỗi chọn sai |
| `tom_tat_tong_quan` | Người học nhờ tóm tắt, liệt kê ý chính hoặc nêu mục tiêu tổng quát của bài/đoạn giảng | `T00825` | `T00060` | Dễ nhầm với `hieu_khai_niem`; phân biệt ở chỗ yêu cầu bao quát nhiều ý hoặc toàn bài thay vì giải thích một khái niệm đơn lẻ |
| `dinh_vi_noi_dung` | Người học hỏi để tìm vị trí/mốc giây trong video hoặc giải thích một đoạn trích cụ thể | `T02104` | `T01522` | Dễ nhầm với `hieu_khai_niem` khi bấm nút giải thích đoạn; phân biệt ở chỗ bám sát đoạn trích/mốc thời gian cụ thể của bài |
| `dinh_huong_lop_hoc` | Người học hỏi về tiến độ, lịch/bài trước, quy mô lớp hoặc phương pháp/trật tự học tập | `T00396` | `T00109` | Dễ nhầm với `ngoai_le_khac`; phân biệt ở chỗ vẫn liên quan tới việc học và bối cảnh lớp học |
| `ngoai_le_khac` | Tin chào hỏi/thử kết nối, câu chuyện ngoài lề/đố vui ngoài bài hoặc tin dò hỏi/lái hệ thống | `T00521` | `T00703` | Dễ nhầm với `dinh_huong_lop_hoc`; phân biệt ở chỗ không phục vụ mục tiêu học kiến thức hay điều phối việc học |

Nhãn "khác" (`ngoai_le_khac`) chiếm bao nhiêu % trong 50 tin: **22,0%** (11 / 50 tin; nếu gộp thêm các tin ngắn/lạc đề ngoài lề thực chất thì cần rà soát sát hơn ở bước gắn nhãn tiếp theo để giữ tỷ lệ ngoài lề ở mức kiểm soát được).
```[cite: 10, 14, 16]