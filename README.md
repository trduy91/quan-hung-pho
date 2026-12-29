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
- `01-outlines/tuong-duong-seven-lives-outline.md`: đề cương tuyển tập ngoại truyện Bảy Đời Người Dưới Thành Tương Dương.
- `01-outlines/luc-phai-ky-outline.md`: đề cương tuyển tập ngoại truyện Lục Phái Ký.
- `03-continuity/prequels/README.md`: chỉ mục bản thảo và continuity của ba tuyển tập ngoại truyện.
- `03-continuity/continuity-log.md`: chỉ mục continuity theo từng phạm vi.
- `03-continuity/unresolved-details.md`: chỉ mục unresolved details theo từng phạm vi.

## Cấu trúc

- `00-world-bible/`: bối cảnh, lịch sử, võ học, thế lực, quy tắc.
- `01-outlines/`: đề cương toàn bộ bộ truyện, từng quyển/Thiên và ngoại truyện.
- `02-novel/volume-XX/`: bản thảo từng chương của các quyển chính, định dạng Markdown.
- `02-novel/prequels/<slug>/`: bản thảo chương của từng tuyển tập ngoại truyện, tách riêng theo slug.
- `03-continuity/`: continuity và unresolved details được tách theo từng phạm vi sáng tác.
- `03-continuity/prequels/`: continuity/unresolved riêng cho từng tuyển tập ngoại truyện; không dùng chung tệp chi tiết.

## Phân công và phạm vi viết

Repository có thể được nhiều AI/tác giả sử dụng song song. Phạm vi của từng AI được xác định bởi chỉ thị hoặc nhiệm vụ riêng được giao; không lấy lịch của một AI làm lệnh cấm đối với AI khác.

- **Phạm vi thường trực của Task GPT hiện tại:** Thiên II – Quần Hùng, gồm Quyển 6–10. Không tự động mở rộng sang Thiên/Quyển hoặc ngoại truyện khác.
- Task GPT làm việc trực tiếp trên nhánh `main`, theo thứ tự chương trong từng quyển; hoàn thành Quyển 6 rồi mới chuyển Quyển 7, tiếp tục đến hết Quyển 10.
- **Phạm vi ngoại truyện được giao riêng:** tuyển tập `Bảy Đời Người Dưới Thành Tương Dương`, độc lập với bốn Thiên và chuỗi 20 quyển chính. Việc giao phạm vi này không làm thay đổi phân công của các AI phụ trách Thiên I–IV.
- Mọi nhiệm vụ khác trong repository vẫn giữ phạm vi riêng được giao cho AI/tác giả tương ứng. Không AI nào tự chuyển sang Thiên/Quyển/tuyển tập khác khi chưa được giao.

## Quy trình viết

Trước mỗi phiên viết, phải đọc phiên bản mới nhất trên nhánh `main` của README, AGENTS, toàn bộ World Bible và writing rules, đề cương đúng phạm vi, continuity/unresolved liên quan và các chương đã tồn tại trong phạm vi đang viết. Với ngoại truyện, phải dùng đúng slug trong `03-continuity/prequels/README.md` và đường dẫn `02-novel/prequels/<slug>/`. Không dựa riêng vào trí nhớ hội thoại. Chỉ viết chương chưa có, đúng thứ tự; cập nhật continuity/unresolved của đúng phạm vi. Không ghi đè chương đã có nếu chưa có yêu cầu sửa cụ thể. Commit các thay đổi thuộc phạm vi được giao trực tiếp lên `main` và xác minh sau commit.

## Quy mô dự kiến

Mỗi quyển chính khoảng 10 chương, mỗi chương khoảng 3.000–4.500 chữ. Ngoại truyện có thể có quy mô riêng theo đề cương được duyệt. Các câu chuyện độc lập, nhưng chi tiết lịch sử và canon nguyên tác phải nhất quán.
