# Quần Hùng Phổ

Bộ tiểu thuyết võ hiệp lấy bối cảnh rộng của Thần Điêu Tam Bộ Khúc, kể về tiểu nhân vật, người vô danh và những phận người ở bên lề các biến cố lớn.

> Không phải ai bước vào giang hồ cũng muốn trở thành đại hiệp. Có người chỉ muốn sống hết một đời bình thường. Nhưng giang hồ chưa bao giờ để người ta được sống bình thường.

## Tài liệu chuẩn

- `AGENTS.md`: quy tắc phân định phạm vi và phối hợp nhiều AI trong repository.
- `00-world-bible/overview.md`: định hướng thế giới và nguyên tắc bám nguyên tác.
- `00-world-bible/writing-rules.md`: quy tắc bắt buộc khi sáng tác.
- `01-outlines/series-outline.md`: đề cương tổng thể 20 quyển.
- `01-outlines/volume-01-outline.md`: đề cương chi tiết Quyển 1.
- `01-outlines/thien-ii-volume-06-10-outline.md`: đề cương Thiên II, Quyển 6–10.
- `03-continuity/continuity-log.md`: chỉ mục continuity theo từng phạm vi.
- `03-continuity/unresolved-details.md`: chỉ mục unresolved details theo từng phạm vi.

## Cấu trúc

- `00-world-bible/`: bối cảnh, lịch sử, võ học, thế lực, quy tắc.
- `01-outlines/`: đề cương toàn bộ bộ truyện và từng quyển/Thiên.
- `02-novel/volume-XX/`: bản thảo từng chương, định dạng Markdown.
- `03-continuity/`: continuity và unresolved details được tách theo từng phạm vi sáng tác.

## Phân công và phạm vi viết

Repository có thể được nhiều AI/tác giả sử dụng song song. Phạm vi của từng AI được xác định bởi chỉ thị hoặc nhiệm vụ riêng được giao; không lấy lịch của một AI làm lệnh cấm đối với AI khác.

- **Task GPT / AI phụ trách Quyển 1:** nhiệm vụ hiện hành là hoàn thành Quyển 1 — *Kẻ Trộm Dưới Chân Chung Nam*, tiếp tục từ chương 6 đến chương 10; hoàn thành chương 10 thì dừng và chờ chỉ thị mới.
- **AI được giao Thiên II:** làm việc theo chỉ thị riêng của người dùng đối với Thiên II — Quyển 6–10. Không bị giới hạn bởi lịch viết Quyển 1; không tự ý thay đổi Quyển 1.
- Không AI nào tự chuyển sang phạm vi khác khi chưa được giao.

## Quy trình viết

Trước mỗi phiên viết, phải đọc phiên bản mới nhất trên nhánh chính của README, AGENTS, world bible, writing rules, đề cương đúng phạm vi, continuity/unresolved đúng phạm vi và các chương đã tồn tại của quyển đang viết. Không dựa riêng vào trí nhớ hội thoại. Chỉ viết các chương chưa có; sau khi viết phải cập nhật đúng tệp continuity/unresolved của phạm vi đó và commit các tệp Markdown. Không ghi đè chương đã có nếu chưa có yêu cầu sửa cụ thể.

## Quy mô dự kiến

Mỗi quyển khoảng 10 chương, mỗi chương khoảng 3.000–4.500 chữ. Quyển độc lập, có thể đọc theo thứ tự bất kỳ, nhưng các chi tiết lịch sử và hệ quả giữa các quyển phải nhất quán.
