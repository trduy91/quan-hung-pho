# Hướng dẫn cho AI làm việc trong repository

## 1. Xác định phạm vi trước khi làm
- Repository phục vụ nhiều AI/tác giả có thể làm việc song song trên các Thiên hoặc Quyển khác nhau.
- Phạm vi công việc của mỗi phiên được xác định bởi chỉ thị trực tiếp của người dùng hoặc nhiệm vụ/automation được giao cho AI đó. Không suy rộng nhiệm vụ của một AI thành lệnh cấm hoặc lệnh viết cho AI khác.
- **Phạm vi cố định của Task GPT hiện tại:** chỉ sáng tác Thiên II – Quần Hùng, Quyển 6–10. Task GPT này không được viết, sửa, biên tập hoặc cập nhật continuity/unresolved của Thiên I, Thiên III, Thiên IV hay tác phẩm thuộc phạm vi tác giả khác.
- Task GPT hiện tại làm việc trực tiếp trên nhánh `main`; thứ tự là Quyển 6 → 7 → 8 → 9 → 10, và trong mỗi quyển phải viết chương theo thứ tự tăng dần.
- Trước khi viết, ghi rõ trong kế hoạch nội bộ: Thiên/Quyển đang phụ trách, chương tiếp theo, và những tệp được phép cập nhật.
- Không tự chuyển sang Thiên/Quyển khác khi chưa được giao. Quy định phạm vi riêng này không hạn chế các AI/tác giả khác được giao phạm vi khác.

## 2. Thứ tự ưu tiên tài liệu
1. Chỉ thị cụ thể mới nhất của người dùng dành cho AI/phiên đang thực hiện.
2. Quy tắc chung trong `00-world-bible/` và `00-world-bible/writing-rules.md`.
3. Đề cương đúng phạm vi được giao trong `01-outlines/`.
4. Continuity và unresolved details đúng phạm vi trong `03-continuity/`.
5. Bản thảo đã commit của chính phạm vi đó.
6. README và đề cương tổng thể để định hướng, không dùng chúng để ghi đè canon chi tiết của phạm vi.

Nếu hai tài liệu cùng cấp mâu thuẫn, không tự chọn tùy tiện: xác định xung đột, kiểm tra commit mới nhất và hỏi người dùng khi ảnh hưởng đến canon.

## 3. Ranh giới giữa các AI
- Tài liệu dùng chung: world bible, quy tắc sáng tác và series outline. Chỉ sửa khi thay đổi áp dụng cho toàn bộ dự án và được người dùng cho phép.
- Tài liệu riêng: outline, bản thảo, continuity và unresolved details theo từng Thiên/Quyển. Chỉ cập nhật phần thuộc phạm vi được giao.
- AI viết Quyển 1 không tự ý sửa continuity của Thiên II; AI viết Thiên II không tự ý sửa continuity Quyển 1.
- Không đưa nhân vật, sự kiện, vật chứng, bí mật hoặc unresolved của một Quyển sang Quyển khác nếu chưa có căn cứ canon.
- Không dùng một continuity log chung làm nơi ghi chép chi tiết của nhiều nhóm sáng tác. Dùng các tệp riêng theo phạm vi; tệp tổng chỉ làm chỉ mục và chứa quy tắc canon chung.

## 4. Quy trình GitHub
- Đọc phiên bản mới nhất trên nhánh `main` trước khi viết hoặc sửa.
- Kiểm tra tệp và chương đã tồn tại; không ghi đè bản thảo đã có nếu chưa được yêu cầu sửa.
- Chỉ commit những tệp thuộc phạm vi được giao, trừ khi người dùng yêu cầu thay đổi cấu trúc chung.
- Sau khi commit, xác minh commit SHA và nội dung trên `main` trước khi báo hoàn tất.
- Nếu không đọc được nguồn mới nhất, có conflict hoặc không có quyền ghi, dừng và báo rõ; không tuyên bố đã lưu.

## 5. Độ dài và chất lượng
Tuân thủ `00-world-bible/writing-rules.md` cùng đề cương đúng phạm vi. Không biến kế hoạch trong outline thành sự kiện đã xảy ra; continuity chỉ ghi những gì bản thảo đã xác lập.
