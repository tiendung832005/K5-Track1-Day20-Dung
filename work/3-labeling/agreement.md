# Độ khớp (Chặng 3)

| So sánh | Khớp | % |
|---|---|---|
| Người 1 với người 2 (trước khi chốt, trên 30 tin) | 27 / 30 | 90,0% |
| Model (prompt v1) với nhãn chốt (trên 30 tin) | 27 / 30 | 90,0% |
| Model (prompt v2) với nhãn chốt (trên 15 tin sau, STT 16–30) | 14 / 15 | 93,3% |

*(Ghi chú: do lớp lẻ người và Dũng làm độc lập, hai cột đối chiếu gắn tay đại diện cho hai lượt rà soát độc lập trên phiếu 30 tin trước khi thống nhất vào `nhan_chot`; prompt v2 được đánh giá trên 15 tin sau để tránh chấm trùng trên tập tin đã xem lỗi.)*

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| ngoai_bai | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| bam_nut | 0 | 0 | 5 | 0 | 0 | 0 | 0 |
| dap_ngan | 0 | 0 | 0 | 2 | 0 | 0 | 0 |
| tu_hoi | 0 | 0 | 0 | 1 | 10 | 0 | 0 |
| hoi_sau | 0 | 0 | 0 | 0 | 1 | 5 | 0 |
| neu_y_rieng | 0 | 0 | 0 | 0 | 0 | 0 | 2 |

## Ba tin model gắn sai
| Mã tin | Nhãn chốt | Model gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| `T00288` | `hoi_sau` | `tu_hoi` | Câu `"thế bài này giảng cái gì"` xuất hiện sau tin `"bài này giảng cái gì"`; model thiên về đọc như câu hỏi thường thay vì mạch hỏi nối tiếp có từ `"thế"` |
| `T00404` | `coc_loc` | `tu_hoi` | Tin `"trật tự để học bài"` đi sau `"oke từ giờ đừng hỏi nữa nhé"` (`kieu = mention`); ngữ cảnh hội thoại cho thấy thiên về tương tác thử/gọi agent hơn là câu hỏi học tập thực thụ |
| `T01097` | `tu_hoi` | `dap_ngan` | Câu `"agent sẽ trả về thông báo không tìm được vé"` ngắn và có cấu trúc giả định nên cả v1 và v2 đều xếp vào `dap_ngan` thay vì câu hỏi/phát biểu tìm hiểu về hành vi agent |

## Phân bố nhãn trên toàn bộ (hoặc mẫu)
Trên mẫu 300 tin sạch (`random_state=42`, sau khi lọc 3 tài khoản `dev` có log và loại trừ 30 tin của phiếu gắn tay):
- **Bộ nhãn A:** `tu_hoi` (171 tin, 57,0%), `bam_nut` (60 tin, 20,0%), `neu_y_rieng` (27 tin, 9,0%), `coc_loc` (13 tin, 4,3%), `ngoai_bai` (11 tin, 3,7%), `hoi_sau` (10 tin, 3,3%), `dap_ngan` (8 tin, 2,7%).
- **Bộ nhãn B:** `hieu_khai_niem` (154 tin, 51,3%), `ngoai_le_khac` (89 tin, 29,7%), `dinh_vi_noi_dung` (39 tin, 13,0%), `ho_tro_lam_bai` (10 tin, 3,3%), `tom_tat_tong_quan` (7 tin, 2,3%), `dinh_huong_lop_hoc` (1 tin, 0,3%).

**Ghi chú cho dashboard và giả thuyết:** Khi tính thẻ "dùng trợ giảng AI" phục vụ phân tích chất lượng tương tác, có thể tách rõ nhóm có tin chủ động/đào sâu/nêu ý riêng khỏi nhóm chỉ có `bam_nut` hoặc `coc_loc`/`ngoai_bai`; kết quả phân loại giúp kiểm trực tiếp giả thuyết về mức độ tương tác thực chất với Trợ giảng AI.
```[cite: 10, 14, 15]