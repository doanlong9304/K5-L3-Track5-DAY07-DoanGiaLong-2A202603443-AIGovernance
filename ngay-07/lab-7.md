# Lab 7: ghi chép của nhóm

**Nhóm:** Đoàn Gia Long (làm cá nhân)   **Thành viên có mặt:** doanlong9304

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?
   Tôi cân nhắc lâu nhất về **S1A_APP** vì nguồn này có 900 hồ sơ và tương quan giữa điểm test với nhãn là **+0,42**. Tôi chốt loại nguồn vì điều khoản “cải thiện dịch vụ” quá chung và hồ sơ thiếu bằng chứng đồng ý riêng cho huấn luyện.
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?
   Số liệu làm tôi bất ngờ nhất là **Cramér’s V = 1,00 giữa tên đệm và giới tính**. Kết quả này khiến tôi chốt bỏ `ho_ten` khỏi đầu vào và chặn cả đặc trưng tên đệm được tách từ cột này.
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.
   **Không.** Tỷ lệ thiếu `nam_kinh_nghiem` ở nữ là **24,6%**, so với **3,3%** ở nam, và tình trạng thiếu có **Cramér’s V = 0,30** với giới tính. Điền 0 sẽ gán giá trị 0 năm kinh nghiệm cho nữ thường xuyên hơn, còn xóa các dòng thiếu sẽ làm giảm tỷ trọng nữ trong tập huấn luyện.
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?
   **DriverFast (A10)** có mức **THAP theo luật** và tác động nội bộ **CAO** vì đề xuất của mô hình ảnh hưởng đến cơ hội được phỏng vấn. Tôi phải đọc kỹ **mục VI.5 của Danh mục QĐ 33/2026**, vì mục này giới hạn ở quản lý nhà nước và dịch vụ công thuộc phạm vi Bộ Xây dựng. DriverFast phục vụ tuyển dụng nội bộ của CaseCo.

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
- Nếu đề xuất bổ sung AI tuyển dụng vào Danh mục, tôi cần thu thập bằng chứng gì về số ứng viên bị ảnh hưởng, tỷ lệ từ chối nhầm theo nhóm và hậu quả đối với cơ hội việc làm? Nhật ký xét duyệt có cho thấy nhân viên đủ thông tin, thời gian và quyền để xem xét, đảo đề xuất của DriverFast, và họ đã thực hiện quyền đó trong những trường hợp nào?

## Ghi nguồn trợ lý AI (RULES.md)
- Dùng Claude Code (trợ lý AI) để hướng dẫn đọc tài liệu, chép câu trả lời do tôi viết vào file, chạy các script tự kiểm và đặt câu hỏi phản biện. Mọi quyết định (nguồn, thuộc tính, kết luận, phân loại, rủi ro) do tôi đưa ra và đã đối chiếu với số liệu trong ket-qua/so-lieu-datasheet.md.
