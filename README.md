# README.md — Lab Day 17: Problem Interview & Insight Synthesis

## 1. Case đã chọn

* **Tên Case:** Case 4 — App ngân hàng: Tự để dành
* **Danh sách thành viên:** Xem chi tiết tại file `TEAM.md` (Nhóm SaoMai)

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

### Solution Directive

Trong app ngân hàng có chế độ “Tự để dành”. Khi chế độ đang bật, cuối mỗi tuần AI dùng các giao dịch, số dư và các khoản sắp phải trả để:

1. Ước tính số tiền người dùng sẽ cần tới cuối tháng.
2. Tính phần dư có thể để dành.
3. Tự chuyển phần dư sang tài khoản tiết kiệm.
4. Gửi thông báo cho biết đã chuyển bao nhiêu.

### Capability trung tính

Khả năng ước tính chính xác số tiền cần thiết cho chi tiêu từ nay đến cuối tháng dựa trên lịch sử giao dịch và các khoản phải trả sắp tới, từ đó xác định phần tiền nhàn rỗi an toàn và tách riêng khoản tiền đó ra khỏi quỹ chi tiêu hàng ngày để tích lũy đều đặn.

### Chuỗi thay đổi được kỳ vọng (Change Narrative)

* **User sẽ biết/làm được gì khác:** Thay vì nhìn số dư tổng mơ hồ và không biết mình được phép cất bao nhiêu, ngay cuối mỗi tuần user biết rõ khoản tiền nào thực sự nhàn rỗi và thấy tiền được tự động tách sang quỹ tiết kiệm mà không cần tự ngồi nhẩm tính hóa đơn.
* **Hành vi phải thay đổi:** User bật và duy trì chế độ tự động, kiểm soát chi tiêu gói gọn trong phần số dư còn lại trên tài khoản chính, và không rút ngược tiền từ tài khoản tiết kiệm ra tiêu cho các khoản mua sắm ngẫu hứng/phát sinh.
* **Trạng thái/Kết quả kỳ vọng:** Số dư tài khoản thanh toán luôn được tự động "gọt" bớt phần dư thừa hàng tuần, chuyển sang trạng thái tích lũy an toàn mà vẫn đảm bảo đủ tiền trả hóa đơn cuối tháng.
* **Output vs Outcome:**
  * **Output:** Lệnh chuyển khoản tự động phần tiền dư sang tài khoản tiết kiệm vào cuối tuần kèm tin nhắn thông báo.
  * **Outcome:** Người dùng hình thành thói quen tích lũy bền vững, cuối tháng thực sự có khoản tiền dư ra mà không rơi vào cảnh thiếu hụt tiền chi tiêu thiết yếu.
* **Logic mắt xích:** *Solution Directive $\rightarrow$ Số tiền dư hàng tuần được tự động trích vào tiết kiệm $\rightarrow$ User chi tiêu kỷ luật theo khoản tiền dự tính và không rút lại tiền tiết kiệm $\rightarrow$ Outcome tích lũy bền vững.*

### Actor (Nhóm đối tượng mục tiêu)

* **Actor chọn điều tra:** Người trẻ có thu nhập cố định hàng tháng (sinh viên hoặc người mới đi làm dưới 3 năm) đang tự quản lý chi tiêu qua app ngân hàng.
* **Lý do chọn:** Có chu kỳ thu nhập – chi tiêu theo tháng rõ ràng, thường xuyên đối mặt với xung đột giữa mong muốn tiết kiệm và thói quen chi tiêu cảm tính/phát sinh, dễ tiếp cận phỏng vấn.

### Situation & Job (JTBD Hypothesis)

* **Mô tả Situation & Job:** Khi kiểm tra số dư tài khoản ngân hàng vào khoảng giữa tháng, người trẻ có thu nhập cố định đang cố trích riêng một khoản tiền nhàn rỗi để cất tiết kiệm bằng cách tự nhẩm trừ các khoản hóa đơn và chi phí sinh hoạt còn lại cho đến kỳ lương tiếp theo.
* **JTBD Statement:** "Khi tài khoản thanh toán vẫn còn tiền vào giữa tháng, tôi muốn xác định nhanh và tách riêng được phần tiền dư an toàn ngay lập tức, để có thể tích lũy được một khoản tiết kiệm đều đặn mà không lo bị thiếu hụt tiền chi trả cho các nhu cầu thiết yếu vào cuối tháng."

### Cặp giả thuyết nguyên nhân (Competing Pain Hypotheses)

* **Pain Hypothesis A (Rào cản về tính toán & dự báo chi tiêu — Giả thuyết nhóm chọn ban đầu):**

  * *Nội dung:* Khi muốn trích tiền tiết kiệm vào giữa tháng, người trẻ gặp khó khăn trong việc xác định chính xác số tiền thực sự dư ra vì các khoản chi lắt nhắt hàng ngày và hóa đơn sắp tới khó ước tính thủ công. Điều này dẫn đến tâm lý e ngại thiếu hụt nên chần chừ không dám cất tiền sớm, hoặc cất xong lại phải rút ngược ra vì tính thiếu tiền sinh hoạt.
  * *Lý do nhóm chọn A ban đầu:* Tính năng cốt lõi của Solution Directive tập trung vào việc ước tính chi tiêu tới cuối tháng để tính phần dư an toàn. Nếu user gặp khó khăn ở khâu tính toán thì tính năng AI ước tính sẽ giải quyết đúng điểm nghẽn.
* **Pain Hypothesis B (Rào cản về kỷ luật, cám dỗ chi tiêu & chi phí phát sinh bất ngờ — Giả thuyết cạnh tranh):**

  * *Nội dung:* Khi nhìn thấy số dư còn khả dụng trong tài khoản thanh toán, người trẻ gặp khó khăn trong việc giữ lại khoản tiền nhàn rỗi đến cuối tháng vì tiền tiết kiệm nằm chung một chỗ với quỹ chi tiêu. Họ dễ bị cuốn vào các quyết định mua sắm ngẫu hứng, ăn uống thả ga, hoặc bị các khoản chi phí phát sinh đột xuất (ốm đau, sửa xe, y tế, học tập) "cắn" vào số dư, dẫn đến cuối tháng bị lẹm hoặc phải rút ngược tiền tiết kiệm ra chi trả.

---

## 3. Conversation Guide (Bản đã dùng phỏng vấn)

### Big 3 — Ba điều quan trọng nhất cần học

1. **Tình huống & Thói quen:** Trong 30 ngày qua, user có thực sự mở app ngân hàng giữa tháng để nhẩm tính tiền dư và cất tiết kiệm không? (Kiểm tra Situation)
2. **Nỗi đau tính toán (Pain A):** Rào cản lớn nhất khiến user chần chừ không cất tiền hay phải rút ngược tiền ra có phải do **khó khăn trong việc tự ước tính/tính toán chi tiêu** đến cuối tháng không? (Câu hỏi đáng sợ — kiểm tra Pain A)
3. **Nỗi đau kỷ luật & Phát sinh (Pain B):** Nguyên nhân thực sự khiến user bị lẹm tiền tiết kiệm là do nhẩm sai tiền hay do **cám dỗ chi tiêu ngẫu hứng và các chi phí phát sinh đột xuất** ngoài kế hoạch? (Kiểm tra Pain B)

### Recruitment Check & Tiêu chí tuyển người

* **Tiêu chí:** Người trẻ (sinh viên/mới đi làm dưới 3 năm) có thu nhập cố định, đang sử dụng app ngân hàng và có nhu cầu tiết kiệm hàng tháng.
* **Câu hỏi xác nhận (Recruitment check):** *"Trong vòng 30 ngày gần đây, bạn có từng mở app ngân hàng lên kiểm tra số dư để xem mình còn bao nhiêu tiền tiêu và cân nhắc cất tiết kiệm không?"*

### Conversation Guide Chi tiết

* **Lời mở đầu:** *"Chào bạn, nhóm mình đang thực hiện một nghiên cứu nhỏ về thói quen quản lý tài chính cá nhân của người trẻ để phục vụ cho bài tập môn học. Buổi trò chuyện kéo dài khoảng 15 phút và chỉ tập trung vào những trải nghiệm thực tế của bạn. Mọi thông tin ghi âm đều được bảo mật và chỉ dùng cho mục đích học tập. Rất cảm ơn bạn đã dành thời gian!"*
* **Story Opener:** *"Bạn có thể kể cho mình nghe về lần gần nhất trong tháng vừa rồi bạn mở app ngân hàng lên kiểm tra số dư và cân nhắc xem mình còn tiêu được bao nhiêu, cất đi được bao nhiêu không?"*
* **Big 3 Questions:**
  1. *Đào sâu hành vi tính toán:* "Lúc mở app ra xem số dư như vậy, bạn đã nhẩm tính và chia tiền chi tiêu - tiết kiệm như thế nào? Có khó khăn gì khi nhẩm không?"
  2. *Đào sâu rào cản cất/rút tiền (Kiểm tra Pain A vs B):* "Có khi nào bạn dự định trích một khoản cất đi nhưng lại chần chừ không cất, hoặc cất rồi sau đó phải rút ngược ra tiêu không? Lần gần nhất chuyện đó xảy ra là khi nào và vì lý do gì?"
  3. *Đào sâu nguyên nhân tiêu lẹm (Kiểm tra Pain B):* "Trong vài tháng qua, điều gì thường khiến bạn dễ bị tiêu lẹm vào khoản tiền đáng lẽ định để dành nhất? (Do nhẩm thiếu tiền sinh hoạt hay do các khoản chi phát sinh/mua sắm?)"
* **Probe Bank (Đào sâu hành vi & hậu quả):**
  * "Lúc đó chuyện gì xảy ra tiếp theo?"
  * "Bạn đã xoay sở bằng cách nào?"
  * "Việc phải rút tiền ra/tiêu lẹm đó kéo theo hậu quả gì cho bạn vào cuối tháng?"
* **Ba phản xạ xử lý khi data lệch:**
  * *Lời khen:* Deflect — Cảm ơn ngắn gọn và quay lại hỏi hành vi quá khứ: *"Cảm ơn bạn. Vậy lần gần nhất bạn thực sự thực hiện việc đó là khi nào?"*
  * *Câu chung chung/Tương lai:* Anchor — Neo về sự kiện cụ thể: *"Bạn có thể kể chi tiết một lần cụ thể gần đây nhất mà bạn gặp tình huống đó không?"*
  * *Ý tưởng/Feature request:* Dig — Đào sâu bài toán hiện tại: *"Ý tưởng đó thú vị đấy! Nhưng hiện tại khi chưa có nó thì bạn đang giải quyết vấn đề đó bằng cách nào?"*

---

## 4. Insight Summary & Hypothesis Verification

### Bảng tổng hợp Insight từ các cuộc phỏng vấn (Interview Records)

| Buổi phỏng vấn và người thực hiện                                                       | Người dùng đã nói hoặc làm gì? (Nguyên văn từ phỏng vấn)                                                                                                                                                                                                                                                                                                                       | Nhóm hiểu điều đó nghĩa là gì? (Phân tích insight)                                                                                                                                                         | Đối chiếu Giả thuyết (Ủng hộ / Bác bỏ) |
| :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------- |
| **Buổi 01**Trần Hữu Tài (Mã HV: 2A202603944)                                         | *"Ví dụ như là mình đang êm... Tự dưng có một cái vấn đề nó xảy ra. Ví dụ như là mình phải đi in hay là mình phải đi sửa xe các kiểu ấy... tự dưng cái số dư của mình nó ít đi rất nhiều... tiền ăn uống này với cả tiền mà mình mua sắm các kiểu ấy... bị bệnh hay là tự dưng xe hỏng..."*                                 | User không gặp khó khăn trong việc tự nhẩm chi tiêu hàng ngày, nhưng bị lẹm/rút tiền tiết kiệm do chi phí phát sinh đột xuất (sửa xe, bệnh tật, in ấn) và cám dỗ mua sắm.               | **Bác bỏ Pain A****Ủng hộ Pain B**    |
| **Buổi 02**Trần Hữu Tài (Mã HV: 2A202603944)Đồng Văn Quyến (Mã HV: 2A202603769) | *"Thường hay chuyển khoản nên là những cái chi tiêu các thứ đồ thì mình nắm ở trong tay hết mình hiểu rõ... Thường thì những cái vấn đề gấp nó sẽ liên quan đến y tế bệnh hay là cần mua thuốc hay là cần đi thăm người thân các thứ đồ thì mình sẽ rút tiền trong tài khoản tiết kiệm."*                                      | User hoàn toàn tự tin và nắm rõ số dư chi tiêu (không bị rào cản tính toán). Rào cản duy nhất bắt buộc họ rút tiền tiết kiệm là các sự cố khẩn cấp về y tế/sức khỏe/người thân. | **Bác bỏ Pain A****Ủng hộ Pain B**    |
| **Buổi 03**Đồng Văn Quyến (Mã HV: 2A202603769)                                      | *"Mình nhận ra là mình đã tiêu gấp ba lần so với các tháng trước tiền xăng xe, tiền ăn uống... Chủ yếu nó vẫn rơi vào những cái tiền phát sinh mà nó không nằm trong kế hoạch thôi... ví dụ mình đang đi đường xe nó hỏng... những cái khoản phát sinh như thế sẽ là cái khoản mà nó cắn vào tiền tiết kiệm nhiều nhất."* | Dù có lập kế hoạch chi tiêu từ đầu, user vẫn bị "cháy túi" và lẹm vào tiết kiệm do các khoản phát sinh ngoài dự kiến và việc chi tiêu vượt mức theo cảm xúc.                          | **Bác bỏ Pain A****Ủng hộ Pain B**    |
| **Buổi 04**Đồng Văn Quyến (Mã HV: 2A202603769)                                      | *"Mình cân đối 3 năm nay gần 3 năm nay mình thường là mình sẽ tự 1 tháng mình sẽ cất đi bao nhiêu rồi đó là quy luật của mình mình sẽ không thay đổi đâu... Hạn mức mình bỏ vào trong việc mình cất thường là sẽ không ảnh hưởng nhiều... Chưa bao giờ tiêu lẹm."*                                                                  | Nhóm user có kỷ luật tài chính cực cao thì tự quản lý rất tốt, không hề gặp rào cản tính toán nhẩm (Pain A). Họ tuân thủ nguyên tắc cố định từ đầu tháng.                            | **Bác bỏ Pain A**                       |

### Insights Đắt Giá Bắt Được Từ Phỏng Vấn (Key Findings)

1. **Insight 1 (Về rào cản tính toán - Pain A):** *User không hề gặp khó khăn hay lo sợ ở khâu tự nhẩm tính số tiền sinh hoạt hàng ngày.* Hầu hết người được phỏng vấn đều khẳng định họ nhẩm tính chi tiêu rất nhanh và nắm rõ hạn mức của mình (*"những cái chi tiêu các thứ đồ thì mình nắm ở trong tay hết mình hiểu rõ"* — Interviewee 2). Nỗi lo "tính thiếu tiền sinh hoạt nên không dám cất tiết kiệm" là một giả định sai của team.
2. **Insight 2 (Về nguyên nhân thực sự gây lẹm tiền tiết kiệm - Pain B vượt trội):** *Nỗi đau lớn nhất khiến người dùng không giữ được tiền tiết kiệm chính là các Khoản chi phí phát sinh đột xuất ngoài kế hoạch (sửa xe, y tế, ốm đau, đi in, thăm người thân) kết hợp với Cám dỗ mua sắm/ăn uống ngẫu hứng khi tiền nằm chung tài khoản.* Dữ liệu phỏng vấn ghi nhận 100% người dùng từng bị lẹm tiền đều chỉ ra lý do này (*"Chủ yếu nó vẫn rơi vào những cái tiền phát sinh mà nó không nằm trong kế hoạch thôi... xe nó hỏng... cắn vào tiền tiết kiệm nhiều nhất"* — Interviewee 3; *"Tự dưng phải đi in hay đi sửa xe các kiểu... bị bệnh bị ốm"* — Interviewee 1).
3. **Insight 3 (Rào cản mới xuất hiện khi xem xét Solution tự động):** Khi thảo luận về giải pháp trích tiền tự động, người dùng không lo lắng về việc AI tính toán sai số tiền dư, mà họ cực kỳ lo ngại về **Quyền riêng tư & Bảo mật dữ liệu (Privacy & Security)** và **Sự phức tạp trong trải nghiệm (UX)** (*"Lo nhất là vấn đề về privacy bảo mật... kẻ gian xâm nhập hệ thống... gửi lệnh không sạch làm mất tiền"* — Interviewee 3; *"Mỗi ngày cứ phải nhập từng dòng từng dòng thì rất lâu"* — Interviewee 1).

### Kết luận đối chiếu Giả thuyết (Hypothesis Status)

* **Giả thuyết Pain Hypothesis A (Rào cản tính toán): BÁC BỎ (REJECTED).**
  * *Lý do:* Không có người dùng nào kể lại việc họ chần chừ cất tiền vì "không biết nhẩm tính chi tiêu tới cuối tháng". Khả năng tự ước tính chi tiêu cơ bản không phải là điểm nghẽn của khách hàng.
* **Giả thuyết Pain Hypothesis B (Rào cản kỷ luật & Chi phí phát sinh): ĐƯỢC ỦNG HỘ MẠNH MẼ (VALIDATED — ĐAU HƠN NHIỀU).**
  * *Lý do:* Bằng chứng thực tế từ tất cả các cuộc phỏng vấn cho thấy việc tiêu lẹm hoặc rút ngược tiền tiết kiệm xảy ra chủ yếu do 2 tác nhân: (1) Chi phí phát sinh bất ngờ ngoài tầm kiểm soát (y tế, hỏng xe, học tập) và (2) Việc để tiền tiết kiệm và tiền chi tiêu chung một tài khoản khiến họ dễ dính cám dỗ mua sắm/ăn uống ngẫu hứng.

### Định hướng điều chỉnh sản phẩm (Product Pivot Direction)

Vì Pain B đau hơn nhiều so với Pain A, sản phẩm không nên tập trung quá nhiều vào tính năng "AI nhẩm tính chi tiêu hộ", mà cần chuyển dịch trọng tâm sang:

1. **Cơ chế phân tách và khóa tiền cứng (Enforced Separation):** Tự động gạt tiền nhàn rỗi sang một không gian/tài khoản tích lũy riêng biệt để tránh cám dỗ chi tiêu nhìn thấy số dư khả dụng.
2. **Quỹ dự phòng phát sinh khẩn cấp (Emergency Buffer):** Tạo riêng một khoản tiền nhỏ cho phép truy cập nhanh khi có sự cố (sửa xe, y tế) mà không làm đứt gãy khoản tiết kiệm dài hạn.
3. **Minh bạch bảo mật & UX đơn giản:** Đảm bảo chuẩn bảo mật cao nhất và cơ chế xác thực an toàn để xóa bỏ rào cản e ngại lộ thông tin ngân hàng của user.

### Ẩn số còn lại cần kiểm chứng thêm (Remaining Unvalidated Assumptions)

1. Liệu user có chấp nhận cho app ngân hàng tự động khóa/chuyển tiền mà không cần bấm xác thực từng lần (OTP/Biometrics) hay không?
2. Mức độ chấp nhận rủi ro của user đối với khoản quỹ dự phòng phát sinh (bao nhiêu % thu nhập là phù hợp cho quỹ phát sinh đột xuất)?

---

## 5. Parking lot

 **Mục đích:** Tập hợp và "tạm cất" các ý tưởng giải pháp sơ khởi nảy sinh trong quá trình làm Lab ngày 17 (từ Solution Directive ban đầu, quá trình phỏng vấn và phần Product Pivot) để nhóm không bị rơi vào bẫy **Fixation Trap** (chốt vội giải pháp đầu tiên) trước khi bước vào giai đoạn khám phá giải pháp.

|     STT     | Ý tưởng giải pháp sơ khởi                                                                                                                                                                | Nguồn gốc (Từ đâu ở Ngày 17)                               | Vấn đề / Insight liên quan                                                                                                                    | Trạng thái & Ghi chú tạm cất                                                                                                                                                      |
| :---------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **AI tự ước tính chi tiêu cuối tháng và chuyển phần dư vào tiết kiệm mỗi cuối tuần**                                                                                     | Solution Directive ban đầu (Case 4)                             | Pain A *(đã bị bác bỏ)*                                                                                                                    | **Tạm cất / Cần xem xét lại:** 4/4 người dùng không gặp khó khăn khi tự nhẩm tính chi tiêu, nên giá trị cốt lõi không nằm ở khâu "AI nhẩm tính hộ".  |
| **2** | **Cơ chế phân tách và khóa tiền cứng (Enforced Separation)** — tự động gạt tiền nhàn rỗi sang tài khoản/không gian tích lũy riêng biệt                             | Product Pivot Direction + hành vi kỷ luật của Interviewee 04  | Insight 2 (Pain B): Để chung số dư dễ dính cám dỗ mua sắm/ăn uống ngẫu hứng                                                          | **Tạm cất cho vòng Ideation:** Cần kiểm chứng thêm mức độ "khóa cứng" và liệu user có chấp nhận tự động trích mà không cần xác thực từng lần không. |
| **3** | **Quỹ dự phòng phát sinh khẩn cấp (Emergency Buffer)** — tách riêng một khoản đệm nhỏ dễ rút nhanh khi có sự cố                                                        | Product Pivot Direction + bằng chứng từ Interviewee 01, 02, 03 | Insight 2 (Pain B): Chi phí đột xuất (sửa xe, y tế/ốm đau, in ấn, thăm người thân) là tác nhân chính làm lẹm tiền tiết kiệm | **Tạm cất cho vòng Ideation:** Cần kiểm chứng tỷ lệ % thu nhập phù hợp cho quỹ đệm và ranh giới giữa "phát sinh bắt buộc" với "chi tiêu ngẫu hứng".      |
| **4** | **Cơ chế bảo mật minh bạch & UX không cần nhập tay (Privacy-first & Low-friction)** — xác thực an toàn (OTP/Biometrics), tự đồng bộ giao dịch thay vì nhập từng dòng | Insight 3 từ Interviewee 01 & 03                                 | Insight 3: User lo ngại rò rỉ dữ liệu/lệnh chuyển tiền không an toàn và ngại thao tác ghi chép thủ công tốn thời gian           | **Tạm cất làm ràng buộc thiết kế (Design Constraint):** Cần xem xét tích hợp như tiêu chuẩn bắt buộc cho mọi phương án giải pháp sau này.                 |
|      5      | **Tích hợp chuyển tiền sang đầu tư / chứng khoán**                                                                                                                               | Hành vi mua/bán cổ phiếu của user (Buổi 02, 04)             | User muốn cảm giác đồng tiền trở nên có ích                                                                                             | Làm loãng bài toán giữ tiền khỏi cám dỗ & chống sốc phát sinh; rủi ro thanh khoản khi cần gấp.                                                                         |

## 6. Reflection (Bài thu hoạch theo buổi phỏng vấn)

### Buổi 01 — Trần Hữu Tài (2A202603944)

1. **Nhìn ra điều gì mới:** Qua phỏng vấn, em nhận ra giả thuyết ban đầu của nhóm về việc user "dở tính toán nhẩm nên ngại cất tiền" là hoàn toàn chủ quan. Người dùng thực tế nhẩm chi tiêu rất nhanh, nỗi đau thực sự của họ đến từ các sự cố bất ngờ như hỏng xe hay ốm đau khiến khoản tiền tính sẵn bị vỡ đê.
2. **Câu hỏi hiệu quả & Điểm lỡ tín hiệu:** Câu hỏi *"Điều gì thường khiến bạn tiêu lẹm vào khoản đã định để dành nhất?"* đã giúp user mở lòng kể rất chi tiết về các vụ hỏng xe, ốm đau. Tuy nhiên, ở đoạn user nói về việc ăn ít đi vào cuối tháng, em đã phản xạ hơi nhanh mà chưa đào sâu xem họ cảm thấy áp lực tâm lý ra sao.
3. **Thay đổi nếu phỏng vấn lại:** Em sẽ tập trung hỏi sâu hơn vào ranh giới giữa "chi tiêu ngẫu hứng" và "chi phí phát sinh bắt buộc" để định hình chính xác tính năng khóa tiền cần linh hoạt đến mức nào.

### Buổi 02 — Trần Hữu Tài (2A202603944) và Đồng Văn Quyến (2A202603769)

1. **Nhìn ra điều gì mới:** Em bất ngờ khi thấy có những user có kỷ luật tài chính cực kỳ sắt đá (3 năm không tiêu lẹm một đồng). Điều này giúp nhóm hiểu rằng giải pháp không thuộc dạng "one-size-fits-all", mà cần phân loại rõ nhóm user thực sự cần hỗ trợ kỷ luật.
2. **Câu hỏi hiệu quả & Điểm lỡ tín hiệu:** Câu hỏi về lần gần nhất phải rút tiền tiết kiệm ra tiêu giúp khai thác được insight đắt giá về lý do y tế/thăm bệnh. Điểm lỡ là khi user nhắc đến chuyện mua cổ phiếu để tiết kiệm, em chưa đào sâu xem rào cản khi họ chuyển từ app ngân hàng sang app chứng khoán là gì.
3. **Thay đổi nếu phỏng vấn lại:** Em sẽ tuyển thêm đối tượng sinh viên hoàn toàn phụ thuộc vào trợ cấp gia đình để so sánh xem nỗi đau chi phí phát sinh của họ có khác biệt so với người đã đi làm hay không.

### Buổi 03 — Đồng Văn Quyến (2A202603769)

1. **Nhìn ra điều gì mới:** Bài học lớn nhất của em là rào cản về Bảo mật (Privacy). Dù nhóm chưa hề pitch tính năng, nhưng khi thảo luận đến việc tự động trích tiền, user đã lập tức bật chế độ phòng thủ về rủi ro lộ số dư tài khoản. Nỗi đau về niềm tin bảo mật đôi khi còn lớn hơn nỗi đau chi tiêu.
2. **Câu hỏi hiệu quả & Điểm lỡ tín hiệu:** Câu hỏi story opener *"Kể cho mình nghe lần gần nhất cách đây 2 ngày bạn mở app..."* rất tốt vì neo đúng vào sự kiện vừa xảy ra (vừa đi học về tiêu gấp 3 lần). Chỗ lỡ tín hiệu là em hơi sa đà vào giải thích cơ chế app khi user đặt câu hỏi ngược lại.
3. **Thay đổi nếu phỏng vấn lại:** Em sẽ giữ phản xạ Deflect tốt hơn, tuyệt đối không giải thích hay phân tích sâu về công nghệ AI để tránh lái góc nhìn của người được phỏng vấn.

### Buổi 04 — Đồng Văn Quyến (2A202603769)

1. **Nhìn ra điều gì mới:** Phỏng vấn thực tế chứng minh quy trình Problem Interview cực kỳ giá trị để giết chết các giả thuyết "hồng ngọc" của team. Nhóm từng nghĩ Pain A rất hay nhưng thực tế Pain B mới là nguyên nhân cốt lõi.
2. **Câu hỏi hiệu quả & Điểm lỡ tín hiệu:** Các câu hỏi trong Probe bank (*"Lúc đó chuyện gì xảy ra tiếp theo?", "Bạn xoay sở thế nào?"*) giúp em khai thác được các hành vi xoay sở thực tế của user (bán cổ phiếu, ăn ít đi, vay mượn).
3. **Thay đổi nếu phỏng vấn lại:** Em sẽ chuẩn bị kỹ hơn các kịch bản đào sâu hành vi khi gặp user quá kỷ luật (người không có pain) để nhanh chóng chuyển hướng khai thác bài học từ thói quen thành công của họ.

---

## 7. AI Support Log (Nhật ký sử dụng AI)

| Hoạt động / Hạng mục                                      | AI đã giúp gì?                                                            | Công cụ / AI sử dụng    | Điểm AI làm sai / hời hợt                                                                                                        | Cách nhóm đã tự kiểm tra & sửa lại                                                                                                                          |
| :------------------------------------------------------------- | :---------------------------------------------------------------------------- | :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Giai đoạn 1: Reverse Solution & Đặt giả thuyết** | Gợi ý cấu trúc chuỗi Change và gợi ý 2 nhánh Pain Hypothesis A & B.  | Gemini / ChatGPT            | AI mặc định coi Pain A (khó khăn tính toán) là nỗi đau chính và đề xuất các tính năng AI rất phức tạp.           | Nhóm đã chủ động phản biện, bổ sung Pain B (cám dỗ chi tiêu & chi phí phát sinh) làm giả thuyết cạnh tranh để mang đi đối chứng.            |
| **Giai đoạn 2: Bóc tách Transcript phỏng vấn**     | Chuyển file âm thanh phỏng vấn (.m4a) thành text transcript thô.        | Whisper / AI Speech-to-Text | Transcript bị ngắt câu sai, viết sai một số thuật ngữ tiếng Việt và từ lóng ("á xế ghi", "tríchch", "app ngân hè"). | Nhóm tự nghe lại từng bản ghi audio, rà soát thủ công và chỉnh sửa lại đúng 100% nguyên văn lời nói của interviewer và interviewee.            |
| **Giai đoạn 3: Tổng hợp Insight & Viết Báo cáo**  | Hỗ trợ dàn trang bảng tổng hợp insight và định dạng khung Markdown. | Gemini Notebook             | AI có xu hướng tóm tắt chung chung lời nói của user và suy đoán thêm các số liệu không có trong phỏng vấn.         | Nhóm lọc bỏ toàn bộ các câu tóm tắt của AI, trích dẫn chính xác từng câu trích dẫn nguyên văn (Exact Quotes) từ transcript vào bảng Insight. |

---
