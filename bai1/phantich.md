
Việc chèn code đo thời gian bằng `System.currentTimeMillis()` trực tiếp vào từng method vi phạm nguyên tắc:


Mỗi class chỉ nên có một trách nhiệm duy nhất.

Ví dụ:
- `TransactionService` chỉ nên xử lý nghiệp vụ giao dịch.
- Nhưng hiện tại class còn phải thực hiện thêm việc đo thời gian và ghi log hiệu năng.

=> Class đang gánh nhiều trách nhiệm:
1. Xử lý business logic
2. Logging hiệu năng

Điều này làm code:
- Bị lặp lại (Code Duplication)
- Khó bảo trì
- Khó mở rộng
- Làm business logic bị rối (Code Tangling)

Logging hiệu năng là một mối quan tâm xuyên suốt (cross-cutting concern), xuất hiện ở nhiều nơi trong hệ thống.

AOP (Aspect Oriented Programming) giúp tách phần logging này ra khỏi business logic để:
- Code sạch hơn
- Dễ bảo trì hơn
- Tái sử dụng tốt hơn
- Không cần viết lặp lại ở từng method