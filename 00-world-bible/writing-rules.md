# Quy tắc sáng tác

## Phạm vi và phối hợp nhiều AI
- Repository có thể có nhiều AI/tác giả cùng làm việc trên các Thiên, Quyển hoặc tuyển tập ngoại truyện khác nhau. Mỗi AI chỉ thực hiện phạm vi được giao trong chỉ thị trực tiếp hoặc nhiệm vụ riêng của mình.
- Lịch viết của một AI không phải lệnh cấm áp dụng cho AI khác.
- **Phạm vi thường trực của Task GPT hiện tại:** Thiên II – Quần Hùng (Quyển 6–10). Phạm vi này không tự động bao gồm các Thiên, Quyển hoặc ngoại truyện độc lập khác; người dùng có thể giao thêm phạm vi cụ thể bằng chỉ thị trực tiếp.
- Task GPT không tự ý viết, sửa, biên tập, di chuyển hoặc xóa nội dung thuộc phạm vi tác giả khác; không cập nhật continuity/unresolved của phạm vi khác nếu chưa được giao.
- Task GPT làm việc trực tiếp trên nhánh `main`, viết Thiên II theo thứ tự Quyển 6 → 7 → 8 → 9 → 10; trong mỗi quyển viết chương chưa có theo thứ tự tăng dần.
- Trước khi làm, xác định rõ phạm vi Thiên/Quyển/tuyển tập, chương hoặc mục tiếp theo và những tệp được phép cập nhật.
- World Bible, writing rules và series outline là tài liệu dùng chung. Outline chi tiết, bản thảo, continuity và unresolved details thuộc phạm vi riêng.
- Chỉ cập nhật continuity/unresolved của phạm vi đang được giao. Không sửa hoặc nhập dữ kiện từ continuity của phạm vi khác nếu chưa có thay đổi canon chung được người dùng chấp thuận.
- Khi cần thay đổi canon dùng chung, nêu rõ ảnh hưởng đến các Thiên/Quyển liên quan; chỉ thực hiện khi có chỉ thị của người dùng.

## Quy trình bắt buộc trước khi viết
1. Đọc phiên bản mới nhất của `README.md`, `AGENTS.md`, toàn bộ World Bible, writing rules và đề cương tổng thể.
2. Đọc đề cương, continuity, unresolved và bản thảo đã tồn tại thuộc đúng phạm vi đang làm; tối thiểu đọc các phần liền trước và mọi phần liên quan đến nhân vật/vật chứng.
3. Xác định chương hoặc mục tiếp theo chưa có trên repo. Không dựa riêng vào trí nhớ hội thoại hoặc bản sao cũ.
4. Nếu dữ kiện xung đột, dừng để đối chiếu; không tự ý phá canon đã commit.
5. Viết đúng thứ tự và cập nhật continuity/unresolved của đúng phạm vi khi cần.

## Nhịp và giới hạn mỗi phiên
- Với các quyển chính: tối đa 5 chương trong một phiên; mục tiêu mỗi chương 3.000–4.500 từ tiếng Việt.
- Ngoại truyện có thể có quy mô ngắn hơn theo đề cương riêng; không áp dụng máy móc định mức chương của quyển chính.
- Phải viết chương truyện hoàn chỉnh có cảnh, hành động, đối thoại tự nhiên, diễn biến và kết cấu; không dùng tóm tắt, dàn ý hoặc kéo dài câu chữ để đạt số lượng.
- Nếu không thể hoàn thành đủ số chương đã nhận mà vẫn đạt chuẩn, báo đúng số chương thực tế và lý do; không tuyên bố đủ chỉ tiêu.
- Viết tuần tự trong phạm vi đã giao; không bỏ qua chương khó hoặc để chương sau thay thế chương trước.

## Văn phong và nội dung
- Tiếng Việt tự nhiên, giàu hình ảnh nhưng tiết chế; tránh lạm dụng thành ngữ, triết lý và lời thoại thuyết giáo.
- Ưu tiên cảnh cụ thể, hành động, lựa chọn và hệ quả hơn là giải thích dài.
- Giữ sắc thái võ hiệp cổ trang; tránh ngôn ngữ hiện đại lạc thời.
- Nhân vật có động cơ pha trộn, giới hạn hiểu biết, điểm mù và mâu thuẫn nội tâm.
- Không thần thánh hóa nhân vật chính; chiến thắng phải đến từ quan sát, chuẩn bị, ứng biến, quan hệ, sai lầm của đối thủ hoặc may mắn có giới hạn.
- Không tạo cứu tinh/deus ex machina, không dựng một âm mưu xuyên suốt chi phối nhiều quyển, không viết lại lịch sử hoặc biến nhân vật hư cấu thành người quyết định biến cố lớn.
- Võ công phải có giới hạn, hao tổn và giá phải trả; người không biết võ không thể đối đầu trực diện cao thủ. Thương tích, bệnh tật, đói rét, mệt mỏi và vật dụng phải liên tục, có hậu quả.

## Nhân vật nguyên tác và sự xuất hiện của đại hiệp
- Nhân vật nguyên tác có thể xuất hiện trực tiếp, không bị giới hạn chỉ ở lời đồn hoặc bóng dáng lịch sử. Sự xuất hiện có thể là một cảnh ngắn, một cuộc gặp thoáng qua hoặc vài câu thoại, miễn là phù hợp với niên đại, địa điểm và tình huống.
- Không cần ép đại hiệp xuất hiện trong mọi truyện. Mỗi lần xuất hiện phải có lý do tự nhiên, đóng góp cho cảnh hoặc cho góc nhìn của nhân vật trung tâm; tránh cameo chỉ để điểm danh.
- Giữ đúng tính cách, giọng nói, kiến thức, quan hệ, năng lực, thương tích và trạng thái sống/chết của nhân vật theo nguyên tác tại thời điểm diễn ra cảnh.
- Đại hiệp có thể tạo ấn tượng, gây áp lực, giúp người thường nhìn thấy một khía cạnh khác của giang hồ, hoặc tham gia một hành động nhỏ vốn phù hợp với canon.
- Không để nhân vật nguyên tác giải quyết hộ xung đột trung tâm của nhân vật mới. Không để nhân vật mới làm thay chiến công, lựa chọn hoặc hành động cốt lõi mà nguyên tác đã giao cho nhân vật canon.
- Không viết lại lời thoại nguyên tác bằng cách sao chép hoặc mô phỏng nguyên văn; hãy sáng tác lời thoại mới phù hợp với tính cách và hoàn cảnh.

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

## Quy cách bản thảo và lưu trữ
- Mỗi chương quyển chính là một tệp Markdown riêng theo cấu trúc `02-novel/volume-XX/chapter-YY.md`.
- Mỗi tuyển tập ngoại truyện phải có namespace riêng theo slug: bản thảo tại `02-novel/prequels/<slug>/chapter-YY.md`; continuity tại `03-continuity/prequels/<slug>-continuity.md`; unresolved tại `03-continuity/prequels/<slug>-unresolved.md`. Danh sách slug được khóa nằm trong `03-continuity/prequels/README.md`.
- Không lưu chương ngoại truyện trong `volume-XX/`, không dùng chung continuity/unresolved chi tiết giữa các tuyển tập và không ghi sự kiện từ outline vào continuity trước khi sự kiện xuất hiện trong bản thảo đã commit.
- Không ghi đè chương hoặc tài liệu đã có nếu không được yêu cầu sửa.
- Sau mỗi chương/lô viết, cập nhật nhân vật, thời gian, địa điểm, vật chứng, thương tích, tiền bạc, món nợ, thông tin đã biết và hệ quả vào continuity của đúng phạm vi; cập nhật unresolved khi phát sinh hoặc giải quyết đầu mối.
- Commit nội dung trực tiếp lên `main` khi được yêu cầu và xác minh commit SHA cùng nội dung sau commit.

## Nhịp làm việc tự động
Mỗi nhiệm vụ tự động tuân theo phạm vi và giới hạn riêng được ghi trong cấu hình nhiệm vụ đó. Không áp dụng lịch của automation này cho AI hoặc nhiệm vụ khác. Trước mỗi phiên phải tải/đọc tài liệu chuẩn mới nhất từ repository.
