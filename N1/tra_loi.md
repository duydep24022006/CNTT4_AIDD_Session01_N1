# Trả lời bài N1 – Sắp xếp việc theo hạn

## 1. Có chấp nhận kế hoạch của Agent không?

**Không. Chọn No, keep planning.**

Lý do: Kế hoạch ban đầu chưa đáp ứng đầy đủ yêu cầu:

- Sử dụng `sort()` trực tiếp có thể làm thay đổi mảng gốc.
- Chưa xử lý rõ các công việc có `due: null`.
- Chưa đảm bảo công việc đã hoàn thành luôn nằm cuối danh sách.
- Chưa nêu rõ cách giữ thứ tự các công việc có cùng ngày đến hạn.

## 2. Những trường hợp kế hoạch còn thiếu

- Công việc chưa hoàn thành phải đứng trước công việc đã hoàn thành.
- Công việc có ngày đến hạn phải đứng trước công việc không có ngày.
- Ngày đến hạn phải được sắp xếp tăng dần.
- Các công việc cùng ngày phải giữ thứ tự ban đầu.
- Mảng gốc phải được giữ nguyên để phục vụ màn hình lịch sử.

## 3. Kết quả mong đợi

Thứ tự ID sau khi sắp xếp:

`T1 → T2 → T4 → T6 → T7 → T8 → T3 → T5`

Mảng ban đầu vẫn giữ nguyên thứ tự:

`T1 → T2 → T3 → T4 → T5 → T6 → T7 → T8`
