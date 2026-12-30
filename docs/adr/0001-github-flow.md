# ADR 0001 · GitHub Flow

**Trạng thái** · Áp dụng cho giai đoạn khởi tạo

## Bối cảnh

Nhóm đang khởi tạo dự án và phân công thành viên. Cần một luồng hợp nhất dễ kiểm tra.

## Quyết định

Duy trì main làm nhánh tích hợp. Tạo nhánh ngắn cho từng đầu việc, mở pull request và cần tối thiểu một lượt duyệt trước khi hợp nhất. Sử dụng checklist kiểm tra trong PR. Khi có CI, đưa kết quả CI vào tiêu chí hợp nhất.

## Lý do

Nhánh ngắn giúp nhóm rà từng thay đổi và liên kết nó với issue. Một nhánh tích hợp phù hợp với giai đoạn khởi tạo. Nhóm sẽ xem lại quyết định khi có nhu cầu duy trì nhiều phiên bản song song.
