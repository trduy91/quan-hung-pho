# Quy tắc sáng tác

## Phạm vi và phối hợp nhiều AI
- Repository có thể có nhiều AI/tác giả cùng làm việc trên các Thiên hoặc Quyển khác nhau. Mỗi AI chỉ thực hiện phạm vi được giao trong chỉ thị trực tiếp hoặc nhiệm vụ riêng của mình.
- Lịch viết của một AI không phải lệnh cấm áp dụng cho AI khác.
- **Task GPT hiện tại chỉ phụ trách Thiên II – Quần Hùng (Quyển 6–10).** Đây là giới hạn phạm vi của task này, không phải lệnh cấm các AI/tác giả khác thực hiện Thiên/Quyển mà họ được giao.
- Task GPT không viết, sửa, biên tập, di chuyển hoặc xóa nội dung của Thiên I, Thiên III, Thiên IV hay tác phẩm thuộc phạm vi tác giả khác. Không cập nhật continuity/unresolved của các phạm vi đó.
- Task GPT làm việc trực tiếp trên nhánh `main`, viết theo thứ tự Quyển 6 → 7 → 8 → 9 → 10; trong mỗi quyển viết chương chưa có theo thứ tự tăng dần.
- Trước khi làm, xác định rõ phạm vi Thiên/Quyển, chương tiếp theo và các tệp thuộc quyền cập nhật. Không tự chuyển phạm vi.
- World Bible, writing rules và series outline là tài liệu dùng chung. Outline chi tiết, bản thảo, continuity và unresolved details thuộc phạm vi riêng.
- Chỉ cập nhật continuity/unresolved của Thiên II khi đang làm task này. Không sửa hoặc nhập dữ kiện từ continuity của phạm vi khác nếu chưa có thay đổi canon chung được người dùng chấp thuận.
- Khi cần thay đổi canon dùng chung, nêu rõ ảnh hưởng đến các Thiên/Quyển liên quan và chờ chỉ thị nếu thay đổi vượt quá phạm vi được giao.

## Quy trình bắt buộc trước khi viết
1. Đọc phiên bản mới nhất của `README.md`, `AGENTS.md`, toàn bộ World Bible, writing rules và đề cương tổng thể.
2. Đọc đề cương Thiên II `01-outlines/thien-ii-volume-06-10-outline.md`, continuity `03-continuity/thien-ii-continuity.md`, unresolved `03-continuity/thien-ii-unresolved.md` và toàn bộ chương đã tồn tại thuộc quyển đang viết; tối thiểu đọc các chương liền trước và mọi chương có liên quan đến nhân vật/vật chứng.
3. Xác định số chương tiếp theo chưa có trên repo. Không dựa riêng vào trí nhớ hội thoại hoặc bản sao cũ.
4. Nếu dữ kiện xung đột, dừng để đối chiếu; không tự ý phá canon đã commit.
5. Viết đúng thứ tự; sau mỗi chương kiểm tra continuity và cập nhật continuity/unresolved của Thiên II khi cần.

## Nhịp và giới hạn mỗi phiên
- Mục tiêu mỗi ngày ít nhất 5 chương; tối đa 5 chương trong một phiên. Không viết quá 5 chương trong một phiên dù còn thời gian.
- Mỗi chương mục tiêu 3.000–4.500 từ tiếng Việt. Phải là chương truyện hoàn chỉnh có cảnh, hành động, đối thoại tự nhiên, diễn biến và kết cấu; không dùng tóm tắt, dàn ý hoặc kéo dài câu chữ để đạt số lượng.
- Nếu không thể hoàn thành đủ 5 chương đạt chuẩn, báo đúng số chương thực tế và lý do; không tuyên bố đủ chỉ tiêu. Phiên sau tiếp tục từ chương chưa hoàn thành đầu tiên.
- Viết tuần tự trong từng quyển; hoàn tất Quyển 6 mới chuyển Quyển 7, lần lượt đến Quyển 10. Không bỏ qua chương khó hoặc để chương sau thay thế chương trước.

## Văn phong và nội dung
- Tiếng Việt tự nhiên, giàu hình ảnh nhưng tiết chế; tránh lạm dụng thành ngữ, triết lý và lời thoại thuyết giáo.
- Ưu tiên cảnh cụ thể, hành động, lựa chọn và hệ quả hơn là giải thích dài.
- Giữ sắc thái võ hiệp cổ trang; tránh ngôn ngữ hiện đại lạc thời.
- Nhân vật có động cơ pha trộn, giới hạn hiểu biết, điểm mù và mâu thuẫn nội tâm.
- Không thần thánh hóa nhân vật chính; chiến thắng phải đến từ quan sát, chuẩn bị, ứng biến, quan hệ, sai lầm của đối thủ hoặc may mắn có giới hạn.
- Không dùng nhân vật nguyên tác để cứu nguy hay giải quyết xung đột thay nhân vật mới.
- Không tạo cứu tinh/deus ex machina, không dựng một âm mưu xuyên suốt chi phối nhiều quyển, không viết lại lịch sử hoặc biến nhân vật hư cấu thành người quyết định biến cố lớn.
- Võ công phải có giới hạn, hao tổn và giá phải trả; người không biết võ không thể đối đầu trực diện cao thủ. Thương tích, bệnh tật, đói rét, mệt mỏi và vật dụng phải liên tục, có hậu quả.

## Hội thoại — tham khảo tinh thần truyện Kim Dung
- Lấy hội thoại trong truyện Kim Dung làm tham chiếu về **nghệ thuật đối thoại**, không sao chép câu chữ, đoạn thoại, cách diễn đạt đặc trưng hoặc tái tạo nguyên văn một tác phẩm cụ thể.
- Mỗi nhân vật nói năng theo xuất thân, tuổi tác, nghề nghiệp, học thức, địa vị, vùng miền và hoàn cảnh. Không để mọi nhân vật cùng một giọng văn.
- Lời thoại cần có mục đích: dò xét, che giấu, mặc cả, thăm dò, khiêu khích, giảng hòa, thử lòng, tranh luận hoặc giành thế chủ động. Tránh để nhân vật nói chỉ nhằm giải thích điều người đọc đã biết.
- Ưu tiên lời ít ý nhiều: câu nói có thể mang nghĩa bề mặt và hàm ý; nhân vật có thể nói tránh, nói mát, đánh tráo trọng tâm, giả ngu, dùng điển tích hoặc hỏi ngược khi phù hợp với vốn hiểu biết.
- Tạo nhịp đối đáp linh hoạt: câu ngắn khi căng thẳng, lời vòng vo khi đấu trí, khoảng lặng hoặc hành động chen vào khi lời nói không còn đủ sức diễn đạt.
- Hài hước nên phát sinh từ tính cách, hiểu lầm, tương phản địa vị hoặc tình thế; tránh biến mọi cuộc trò chuyện thành màn tung hứng dí dỏm.
- Tranh luận võ lâm cần thể hiện khác biệt về quan niệm, danh phận, ân oán và lợi ích; không biến nhân vật thành người phát ngôn cho tác giả.
- Lời thoại cổ trang phải dễ hiểu với độc giả hiện đại nhưng không dùng tiếng lóng, thuật ngữ hay lối nói hiện đại lạc thời.
- Không lạm dụng câu đối, thành ngữ, lời răn dạy, triết lý hoặc cách xưng hô khoa trương. Chỉ dùng khi hợp nhân vật và đúng thời điểm.
- Để cá tính lộ ra qua điều nhân vật né tránh, cách họ gọi người khác, điều họ không chịu nói và phản ứng sau lời đối phương — không chỉ qua lời tự giới thiệu.
- Đại hiệp, cao thủ, kẻ giang hồ lão luyện, người buôn bán và dân thường phải có cách giao tiếp khác nhau; trí tuệ thể hiện qua lựa chọn lời nói chứ không phải ai cũng nói lời sắc bén.

## Võ học và chiến đấu
- Thể hiện chênh lệch võ công rõ ràng. Người không biết võ không thể đối đầu trực diện cao thủ.
- Không trao bí kíp, nội công hoặc năng lực đột phá tùy tiện.
- Địa hình, thương tích, mệt mỏi, vũ khí và tâm lý đều ảnh hưởng kết quả.
- Môn phái và thế lực không hoàn toàn tốt/xấu; sai phạm của cá nhân không đại diện mặc định cho toàn bộ tổ chức.

## Quy cách bản thảo
- Mỗi chương là một tệp Markdown riêng: `02-novel/volume-XX/chapter-YY.md`.
- Dòng đầu là tiêu đề chương dạng `# Chương YY — Tên chương`.
- Mục tiêu 3.000–4.500 từ tiếng Việt/chương.
- Không ghi đè chương đã có nếu không được yêu cầu sửa.
- Sau mỗi chương/lô viết, cập nhật nhân vật, thời gian, địa điểm, vật chứng, thương tích, tiền bạc, món nợ, thông tin đã biết và hệ quả vào continuity Thiên II; cập nhật unresolved khi phát sinh hoặc giải quyết đầu mối.
- Commit bản thảo và continuity/unresolved tương ứng trực tiếp lên `main`; xác minh commit SHA và nội dung sau commit. Không tuyên bố đã lưu nếu GitHub chưa xác nhận.

## Nhịp làm việc tự động
Mỗi nhiệm vụ tự động tuân theo phạm vi và giới hạn riêng được ghi trong cấu hình nhiệm vụ đó. Không áp dụng lịch của automation này cho AI hoặc nhiệm vụ khác. Trước mỗi phiên phải tải/đọc tài liệu chuẩn mới nhất từ repository.
