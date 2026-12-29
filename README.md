# Quần Hùng Phổ

Bộ tiểu thuyết võ hiệp lấy bối cảnh rộng của Thần Điêu Tam Bộ Khúc, kể về tiểu nhân vật, người vô danh và những phận người ở bên lề các biến cố lớn.

> Không phải ai bước vào giang hồ cũng muốn trở thành đại hiệp. Có người chỉ muốn sống hết một đời bình thường. Nhưng giang hồ chưa bao giờ để người ta được sống bình thường.

## Tài liệu chuẩn

- `AGENTS.md`: quy tắc phân định phạm vi và phối hợp nhiều AI trong repository.
- `00-world-bible/overview.md`: định hướng thế giới và nguyên tắc bám nguyên tác.
- `00-world-bible/writing-rules.md`: quy tắc bắt buộc khi sáng tác.
- `01-outlines/series-outline.md`: đề cương tổng thể 20 quyển.
- `01-outlines/volume-01-outline.md`: đề cương chi tiết Quyển 1.
- `01-outlines/thien-i-volume-01-05-outline.md`: đề cương phát triển chi tiết Thiên I, Quyển 1–5.
- `01-outlines/thien-i-seven-freaks-prequels-outline.md`: đề cương ngoại truyện Giang Nam thất quái.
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

- **Task GPT hiện tại:** chỉ phụ trách **Thiên II – Quần Hùng, gồm Quyển 6–10**. Không viết, sửa, biên tập hoặc cập nhật continuity/unresolved của Thiên I, Thiên III, Thiên IV hay tác phẩm/phạm vi của tác giả khác.
- Task GPT làm việc trực tiếp trên nhánh `main`, theo thứ tự chương trong từng quyển; hoàn thành Quyển 6 rồi mới chuyển sang Quyển 7, tiếp tục đến hết Quyển 10.
- Mọi nhiệm vụ khác trong repository vẫn giữ phạm vi riêng được giao cho AI/tác giả tương ứng. Việc Task GPT chỉ làm Thiên II không cấm tác giả khác làm phạm vi của họ.
- Không AI nào tự chuyển sang Thiên/Quyển khác khi chưa được giao.

## Quy trình viết

Trước mỗi phiên viết, phải đọc phiên bản mới nhất trên nhánh `main` của README, AGENTS, toàn bộ World Bible và writing rules, series outline, đề cương Thiên II, continuity/unresolved của Thiên II và các chương đã tồn tại trong quyển đang viết. Không dựa riêng vào trí nhớ hội thoại. Chỉ viết chương chưa có, đúng thứ tự; sau mỗi chương/lô phải kiểm tra logic và cập nhật đúng tệp continuity/unresolved của Thiên II. Không ghi đè chương đã có nếu chưa có yêu cầu sửa cụ thể. Commit các thay đổi thuộc Thiên II trực tiếp lên `main` và xác minh sau commit.

## Quy mô dự kiến

Mỗi quyển khoảng 10 chương, mỗi chương khoảng 3.000–4.500 chữ. Quyển độc lập, có thể đọc theo thứ tự bất kỳ, nhưng các chi tiết lịch sử và hệ quả giữa các quyển phải nhất quán.
