# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Đoàn Gia Long (làm cá nhân)
**Phiên bản tập dữ liệu:** v1 · nguồn giữ lại: S1B_APP (đã loại 23 hồ sơ có `phan_doi_huan_luyen=co`) · 977 hồ sơ · lập ngày 08/12/2026

## 1. Động cơ

- Tập dữ liệu được lập để huấn luyện và kiểm định DriverFast, mô hình hỗ trợ sàng lọc hồ sơ ứng tuyển tài xế tại CaseCo. Phòng Tuyển dụng tài xế là đơn vị nghiệp vụ sử dụng kết quả. Tài liệu lab chưa xác định ai yêu cầu lập tập dữ liệu hoặc ai cấp kinh phí cho dự án.
- DriverFast đề xuất duyệt hoặc từ chối từng hồ sơ cho nhân viên tuyển dụng CaseCo. Nhân viên xem xét đề xuất và chịu trách nhiệm về quyết định cuối cùng đối với ứng viên.

## 2. Thành phần

- Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua ứng dụng CaseCo. Sau khi lọc, còn **977 hồ sơ** từ `S1B_APP`.
- **Giới tính:** Nam 87,5%, nữ 12,5%. **Nhóm tuổi:** Dưới 30 tuổi 26,8%, 30–39 tuổi 42,8%, 40–49 tuổi 26,3%, từ 50 tuổi trở lên 4,1%. **Khu vực:** Nội thành 43,7%, ngoại thành 36,6%, tỉnh lân cận 19,7%. Hai nhóm dưới 15% là **nữ** và **từ 50 tuổi trở lên**. Tỷ số tỷ lệ duyệt thấp nhất/cao nhất theo giới tính, nhóm tuổi và khu vực lần lượt là **0,88**, **0,77** và **0,66**. Nhóm tuổi và khu vực dưới ngưỡng **0,80**.
- Ứng viên nữ có điểm test trung bình **75,4/100** và tỷ lệ duyệt **47,5%**, so với **73,2/100** và **54,0%** ở ứng viên nam.
- `nam_kinh_nghiem` thiếu ở **58 hồ sơ**. Tỷ lệ thiếu ở nữ là **24,6%** (30/122), cao hơn nam (**3,3%**, 28/855).
- `ho_ten` nhận diện trực tiếp ứng viên và `ma_ho_so` định danh hồ sơ. Các biến đại diện gồm tên đệm đối với giới tính (**V = 1,00**), `thiet_bi` đối với nhóm tuổi (**V = 0,33**) và tình trạng thiếu `nam_kinh_nghiem` đối với giới tính (**V = 0,30**).

## 3. Thu thập

- `S1A_APP` và `S1B_APP` đều do ứng viên tự nộp qua ứng dụng CaseCo để xét tuyển tài xế. `S1A_APP` (2023–2024) chỉ có điều khoản chung về cải thiện dịch vụ, còn `S1B_APP` (2025–2026) có ô đồng ý riêng, không bật sẵn, nêu rõ việc dùng hồ sơ đã ẩn tên để huấn luyện. `S2_MOI_GIOI` là danh sách mua từ công ty môi giới với giá 120 triệu đồng, mục đích thu thập ban đầu chưa rõ và thiếu bằng chứng đồng ý cho huấn luyện. `S3_DOI_TAC` được chuyển giao khi sáp nhập để phục vụ vận hành đội xe, không có sự đồng ý cho huấn luyện.
- Loại `S1A_APP` vì thiếu bằng chứng đồng ý riêng cho huấn luyện. Loại `S2_MOI_GIOI` vì thiếu bằng chứng đồng ý và nhãn do môi giới tự gán có tương quan yếu với điểm test (**r = −0,11**), còn `S3_DOI_TAC` bị loại vì hợp đồng chỉ ghi mục đích vận hành và nhãn được gán theo tiêu chí tuyển dụng của hãng cũ. Giữ `S1B_APP` sau khi loại **23 hồ sơ** đã phản đối, còn **977 hồ sơ**, và ẩn tên trước khi huấn luyện.

## 4. Tiền xử lý và gán nhãn

- Nhãn `ket_qua` là quyết định duyệt hoặc từ chối do nhân viên tuyển dụng CaseCo ghi nhận. Tài liệu nguồn chưa nêu đầy đủ tiêu chí và trọng số mà nhân viên đã dùng. Nhãn có thể phản ánh thiên lệch trong xét duyệt trước đây, chẳng hạn nữ có điểm test trung bình cao hơn nam (75,4 so với 73,2) nhưng tỷ lệ duyệt thấp hơn (47,5% so với 54,0%).
- Tôi loại toàn bộ hồ sơ từ `S1A_APP`, `S2_MOI_GIOI`, `S3_DOI_TAC` và **23 hồ sơ** có `phan_doi_huan_luyen=co` từ `S1B_APP`, còn **977 hồ sơ**. Sau khi lọc, tôi bỏ `nguon`, `nam`, `ho_ten`, `thiet_bi`, `hon_nhan` và `phan_doi_huan_luyen` khỏi tập huấn luyện. `ma_ho_so` chỉ dùng để đối chiếu, `ket_qua` dùng làm nhãn, còn `tuoi`, `gioi_tinh`, `khu_vuc` và `nam_kinh_nghiem` được giữ riêng để kiểm định.

## 5. Mục đích sử dụng

- Dùng để huấn luyện và kiểm định DriverFast, hỗ trợ nhân viên CaseCo xem xét hồ sơ ứng tuyển tài xế. Nhân viên tuyển dụng chịu trách nhiệm về quyết định cuối cùng.
- Không dùng điểm mô hình để tự động từ chối hồ sơ. Không tái sử dụng tập dữ liệu cho quảng cáo, chấm điểm tín dụng hoặc tuyển vị trí khác.

## 6. Phân phối

- Theo ma trận truy cập đề xuất, nhân viên được phân quyền xử lý hồ sơ có thể xem bản gốc khi cần đối chiếu. Nhóm phát triển mô hình dùng bản đã ẩn tên chứa đặc trưng và nhãn, còn nhóm kiểm định công bằng được cấp quyền riêng để xem các trường kiểm định. Tập dữ liệu cấp hồ sơ chỉ dùng nội bộ CaseCo.

## 7. Bảo trì

- Đề xuất **Trưởng phòng Tuyển dụng tài xế** làm owner của tập dữ liệu. Rà soát và cập nhật **hằng quý**, đồng thời kiểm tra lại danh sách đồng ý và phản đối trước mỗi lần tạo phiên bản huấn luyện.
- Khi yêu cầu xóa hoặc phản đối được xác nhận, ghi nhận yêu cầu và loại hồ sơ khỏi các tập huấn luyện tiếp theo. Với yêu cầu xóa được chấp nhận, xóa hồ sơ khỏi các bản dữ liệu thuộc phạm vi yêu cầu và ghi lại bằng chứng xử lý. Nếu hồ sơ đã được dùng để huấn luyện, đối chiếu nhật ký phiên bản để xác định mô hình bị ảnh hưởng, đánh giá việc huấn luyện lại và kiểm định phiên bản thay thế trước khi phát hành.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi loại 23 hồ sơ đã phản đối, nguồn S1B_APP còn 977 hồ sơ có đồng ý riêng cho mục đích huấn luyện. Nhãn lịch sử có tỷ số duyệt dưới 0,80 theo nhóm tuổi (0,77) và khu vực (0,66), nên cần kiểm định mô hình trên tập độc lập được chấm lại theo tiêu chí tuyển dụng thống nhất. Trước khi phát hành, cần kiểm tra đầu vào để loại biến đại diện như loại thiết bị và tình trạng thiếu kinh nghiệm.
