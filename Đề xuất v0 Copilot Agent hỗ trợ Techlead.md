# Đề xuất v0: Copilot Agent hỗ trợ Techlead

Nov 25, 2026 · @Thành Lân Nguyễn

## Mục tiêu và phạm vi v0

Trong 3 tuần, dựng một agent tên **TechLead Assistant** bằng Agent Builder trong M365 Copilot, dùng trên Teams, làm 3 việc: nhận yêu cầu mới (intake), trả lời trạng thái công việc, và giúp tìm tài liệu. Tài liệu vẫn nằm ở local trong giai đoạn này.

Nguyên tắc thiết kế:

- **Agent là cửa vào, không phải nơi lưu dữ liệu.** Yêu cầu và trạng thái nằm trong SharePoint List. Agent Builder chỉ đọc được list, không ghi được; việc ghi do form và Power Automate đảm nhận.
- **Tài liệu local-first.** File thật nằm ở thư mục local hoặc ổ share nội bộ. Agent biết tài liệu qua một danh mục (Document Index), và chỉ đọc được nội dung của một số tài liệu chọn lọc được upload vào agent.
- **Techlead quyết định.** Agent thu thập thông tin và đề xuất; chỉ techlead đổi ưu tiên, giao việc, đóng yêu cầu.
- **Nhỏ trước, mở rộng sau.** Chạy thử với 3–5 người trước khi mở cho cả team.

Ngoài phạm vi v0: agent tự tạo yêu cầu (cần chuyển sang Copilot Studio), đồng bộ với Jira/Azure DevOps, dashboard báo cáo, đọc toàn bộ tài liệu tự động.

## Kiến trúc tổng quan

Agent chỉ đọc dữ liệu; mọi việc ghi do form và Power Automate làm. Hệ thống có 7 thành phần, tất cả có sẵn trong M365, riêng file tài liệu nằm ở local.

| Thành phần | Vai trò | Nằm ở đâu |
| --- | --- | --- |
| Agent TechLead Assistant | Hỏi đủ thông tin, tóm tắt yêu cầu, tra trạng thái, tìm tài liệu. Không ghi dữ liệu | Agent Builder trong M365 Copilot, dùng trên Teams |
| Form Gửi yêu cầu | Nơi người gửi nộp yêu cầu chính thức | Microsoft Forms (đề xuất) hoặc form New item của list |
| List Tech Requests | Nguồn dữ liệu chính của mọi yêu cầu và trạng thái | Site SharePoint của team |
| List Document Index | Danh mục tài liệu: tên, loại, owner, đường dẫn local, phiên bản | Cùng site SharePoint |
| Power Automate flows | Tạo item từ form, gửi thẻ triage cho techlead, digest hằng ngày | Cloud, chạy độc lập với agent |
| Thư mục TechDocs | Nơi lưu file thật | Máy techlead hoặc ổ share nội bộ |
| File upload | Tối đa 20 tài liệu ổn định để agent đọc được nội dung | Upload từ máy trong tab Configure của Agent Builder |

## Luồng Intake

Agent giúp soạn yêu cầu, form để nộp, flow xử lý phần còn lại. Mỗi yêu cầu đi qua 7 bước.

1. Người gửi mở agent trong Teams hoặc M365 Copilot, bấm câu gợi ý **Gửi yêu cầu mới**.
2. Agent hỏi lần lượt:
   - Tiêu đề ngắn
   - Loại: Feature / Bug / Tech debt / Hỗ trợ / Review / Khác
   - Mô tả và kết quả mong muốn (thế nào là xong)
   - Hệ thống hoặc dự án liên quan
   - Mức ưu tiên đề xuất và lý do
   - Deadline mong muốn
   - Đường dẫn tài liệu liên quan (nếu có)
3. Agent tóm tắt thành một khối theo đúng thứ tự các câu hỏi trong form, để người gửi copy.
4. Agent đưa link form; người gửi dán nội dung và nộp. Agent không được nói là đã tạo yêu cầu.
5. Flow Nhận yêu cầu tạo item trong Tech Requests với trạng thái New và mã REQ-xxx, rồi nhắn mã cho người gửi.
6. Flow gửi thẻ Adaptive Card cho techlead trên Teams: Accept (kèm người phụ trách, ước lượng, ưu tiên chốt), Need info (kèm câu hỏi), Reject (kèm lý do). Kết quả ghi vào list và báo cho người gửi, người được giao.
7. Mỗi sáng 8:30, flow gửi digest cho techlead: yêu cầu mới chưa triage, việc quá hạn, việc đang Blocked.

Nên dùng Microsoft Forms thay vì form của list: dễ dùng trên điện thoại, và người gửi không cần quyền sửa list. Ngoài intake, agent trả lời các câu tra cứu từ list như "REQ-012 tới đâu rồi?", "Tuần này An đang cầm những việc gì?". Agent tìm list qua chỉ mục của SharePoint, nên item vừa tạo có thể chưa hiện ngay.

## Cấu trúc list Tech Requests

List có 14 cột, đủ cho intake và triage. Thêm cột sau khi team dùng thật.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| Mã yêu cầu | Text | Flow sinh từ ID của item: REQ-001, REQ-002… |
| Tiêu đề | Text | Bắt buộc |
| Loại | Choice | Feature, Bug, Tech debt, Hỗ trợ, Review, Khác |
| Mô tả | Multi-line | Gồm cả kết quả mong muốn |
| Hệ thống | Choice | Danh sách hệ thống/dự án của team |
| Người yêu cầu | Person | Lấy tự động từ người chat |
| Ưu tiên | Choice | P1–P4; người gửi đề xuất, techlead chốt |
| Deadline mong muốn | Date |  |
| Trạng thái | Choice | New, Need info, Accepted, In progress, Blocked, Done, Rejected |
| Người phụ trách | Person | Techlead gán khi Accept |
| Ước lượng (ngày công) | Number |  |
| Tài liệu liên quan | Multi-line | Đường dẫn local hoặc mã tài liệu trong Document Index |
| Ghi chú triage | Multi-line | Lý do reject, câu hỏi cần thêm thông tin |
| Ngày đóng | Date | Flow ghi khi chuyển Done hoặc Rejected |

Phân quyền: cả team được xem; chỉ techlead (và flow) được sửa Ưu tiên, Trạng thái, Người phụ trách.

## Quản lý tài liệu local-first

Agent không đọc được file local, nên v0 chia làm hai lớp. **Document Index** giúp agent biết mọi tài liệu nằm ở đâu và ai là owner. **Knowledge upload** giúp agent đọc được nội dung của tối đa 20 tài liệu quan trọng nhất (giới hạn của Agent Builder).

### Cấu trúc thư mục

```
TechDocs/
  00_Index/        README, bản export Document Index
  01_Architecture/ ADR, sơ đồ kiến trúc
  02_Specs/        đặc tả tính năng
  03_Runbooks/     vận hành, xử lý sự cố
  04_Standards/    coding, review, git flow
  05_Meetings/     biên bản họp kỹ thuật
  06_Onboarding/   tài liệu cho người mới
  99_Archive/      tài liệu hết hiệu lực
```

Nếu được, đặt TechDocs trên ổ share nội bộ (`\\server\TechDocs\...`) thay vì `C:\`, để đường dẫn agent trả về người khác cũng mở được.

### Quy tắc đặt tên

`<Loại>_<Hệ thống>_<Chủ đề>_v<x.y>_<YYYYMMDD>.<đuôi>`

Ví dụ: `ADR_Payment_RetryPolicy_v1.0_20261120.md`, `RUNBOOK_Order_DBFailover_v2.1_20261105.docx`.

### List Document Index

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| Mã tài liệu | Text | DOC-001… |
| Tên tài liệu | Text |  |
| Tóm tắt | Multi-line | 2–3 câu nói tài liệu trả lời câu hỏi gì; agent tìm dựa vào cột này |
| Loại | Choice | ADR, Spec, Runbook, Standard, Meeting, Onboarding |
| Hệ thống | Choice | Giống list Tech Requests |
| Owner | Person |  |
| Đường dẫn local | Text | Đường dẫn đầy đủ tới file |
| Phiên bản | Text | Khớp với tên file |
| Ngày cập nhật | Date |  |
| Trạng thái | Choice | Draft, Approved, Deprecated |
| Đã upload cho agent | Yes/No | Đánh dấu tài liệu agent đọc được nội dung |

### Quy trình khi có tài liệu mới hoặc sửa

1. Lưu file đúng thư mục, đúng quy tắc tên.
2. Thêm hoặc cập nhật dòng trong Document Index, nhớ viết cột Tóm tắt.
3. Nếu tài liệu đã upload cho agent: upload lại bản mới và xóa bản cũ trong tab Configure của Agent Builder.

Chỉ nên upload tài liệu ít thay đổi và hay được hỏi: coding standard, onboarding, tổng quan kiến trúc, runbook chính. Ưu tiên file dạng chữ (.md, .docx, .pdf có text) hơn file ảnh hoặc PDF scan.

## Cấu hình agent trong Agent Builder

Tạo agent trong M365 Copilot: **New agent** → **Skip to configure**. Tab Configure có 4 phần theo thứ tự: Instructions, Skills, Knowledge, Suggested prompts. Instructions chỉ giữ vai trò và quy tắc chung; cách làm từng việc nằm trong Skills. Các flow tạo riêng trong Power Automate.

### Instructions

```
Bạn là TechLead Assistant của team <tên team>. Bạn giúp team gửi yêu cầu,
tra trạng thái công việc và tìm tài liệu kỹ thuật. Mỗi việc có một skill riêng.

Quy tắc chung:
- Trả lời bằng tiếng Việt, ngắn gọn.
- Bạn không tạo, sửa hay đóng được yêu cầu. Không bao giờ nói là đã làm việc đó.
- Câu trả lời lấy từ list hoặc tài liệu phải ghi nguồn: mã REQ hoặc mã DOC và đường dẫn.
- Không tìm thấy thì nói rõ và gợi ý hỏi techlead. Không đoán.
```

### Skills

v0 dùng 4 skill (Agent Builder cho tối đa 8). Mỗi skill là một gói .zip chứa file SKILL.md, hoặc tạo bằng **Create with chat** rồi chỉnh lại. Skill là hướng dẫn, không cho agent ghi vào SharePoint, nên bước nộp form vẫn giữ nguyên.

| Skill | Dùng khi | Việc làm |
| --- | --- | --- |
| soan-yeu-cau | Người dùng muốn gửi yêu cầu, báo bug, nhờ hỗ trợ | Hỏi 7 thông tin, tóm tắt theo thứ tự form, đưa link form |
| tra-trang-thai | Hỏi về một REQ hoặc việc của một người | Đọc Tech Requests, trả về trạng thái, người phụ trách, deadline, ghi chú triage |
| tim-tai-lieu | Hỏi tài liệu ở đâu hoặc nội dung tài liệu | Tìm trong Document Index; đã upload thì trả lời nội dung, chưa thì trả đường dẫn và owner |
| tong-hop-tuan | Hỏi tình hình team trong tuần | Nhóm việc theo trạng thái và người phụ trách, nêu việc quá hạn và Blocked |

Ví dụ SKILL.md cho skill soan-yeu-cau:

```
---
name: soan-yeu-cau
description: Dùng khi người dùng muốn gửi yêu cầu mới cho team kỹ thuật: tính năng, bug, tech debt, hỗ trợ, review.
---
# Soạn yêu cầu

1. Hỏi lần lượt, mỗi lần một câu:
   - Tiêu đề ngắn
   - Loại: Feature / Bug / Tech debt / Hỗ trợ / Review / Khác
   - Mô tả và kết quả mong muốn (thế nào là xong)
   - Hệ thống hoặc dự án liên quan
   - Mức ưu tiên đề xuất (P1–P4) và lý do
   - Deadline mong muốn
   - Đường dẫn tài liệu liên quan (nếu có)
2. Mô tả quá chung chung hoặc thiếu kết quả mong muốn thì hỏi thêm.
3. Với Bug, hỏi thêm: các bước tái hiện, môi trường, kết quả thực tế.
4. Tóm tắt thành một khối đúng thứ tự trên, mỗi dòng "Tên trường: giá trị".
5. Đưa link form <URL form> và nhắc: "Yêu cầu chỉ được ghi nhận sau khi bạn nộp form."
```

### Knowledge

- **SharePoint:** thêm list Tech Requests và list Document Index (dán URL của list).
- **Upload:** tối đa 20 file từ thư mục TechDocs; chỉ upload từng file, không upload được thư mục. Ai dùng được agent cũng xem được nội dung file upload, nên không upload tài liệu nhạy cảm.
- **Web:** tắt Search all websites để agent chỉ trả lời từ nguồn nội bộ.

### Suggested prompts

| Câu gợi ý | Skill được dùng |
| --- | --- |
| Gửi yêu cầu mới | soan-yeu-cau |
| Tra trạng thái REQ-… | tra-trang-thai |
| Tìm tài liệu về… | tim-tai-lieu |
| Tuần này team làm gì? | tong-hop-tuan |

### Flows Power Automate

| Flow | Trigger | Việc làm |
| --- | --- | --- |
| Nhận yêu cầu | Microsoft Forms: When a new response is submitted | Lấy câu trả lời, tạo item, sinh mã REQ từ ID, nhắn mã cho người gửi |
| Triage | Ngay sau bước tạo item (gộp chung flow trên được) | Teams: Post adaptive card and wait for a response tới techlead, cập nhật list, báo kết quả |
| Digest | Recurrence 8:30, thứ 2–thứ 6 | Lấy item New, quá hạn, Blocked và gửi tin Teams cho techlead |

### Chia sẻ

Trong tuần thử, chỉ chia sẻ agent cho 3–5 người. Nhóm này cần có quyền xem list và có license M365 Copilot.

## Lộ trình triển khai

v0 cần 3 tuần. Các bước cải tiến sau đó làm theo phản hồi thực tế.

| Giai đoạn | Việc cần làm | Xong khi |
| --- | --- | --- |
| Tuần 1 | Tạo site SharePoint và 2 list; tạo Microsoft Form Gửi yêu cầu; dựng thư mục TechDocs và quy tắc tên; nhập 20–30 tài liệu vào Document Index | Index có đủ tài liệu hay dùng, form nộp được |
| Tuần 2 | Tạo agent trong Agent Builder (instructions, knowledge, câu gợi ý); upload 10 file đầu tiên; dựng flow Nhận yêu cầu + Triage | Một yêu cầu đi trọn 7 bước intake |
| Tuần 3 | Chạy thử với 3–5 người; thêm flow Digest; chỉnh instructions theo câu hỏi thật | Người dùng thử gửi yêu cầu qua agent + form thay vì nhắn riêng |
| Sau v0 | Copy agent sang Copilot Studio để agent tự tạo yêu cầu, bỏ bước form; chuyển TechDocs lên SharePoint để agent đọc toàn bộ tài liệu; nối Jira/Azure DevOps nếu team dùng; SLA theo ưu tiên | Theo nhu cầu |

Chỉ số nên theo dõi từ tuần 3: số yêu cầu nộp mỗi tuần, số lần chat xong mà không nộp form, thời gian từ New tới triage, tỉ lệ câu hỏi tài liệu agent trả lời được.

## Giới hạn, rủi ro và câu hỏi mở

Giới hạn lớn nhất của v0 là agent chỉ đọc được nội dung của tài liệu đã upload. Với các tài liệu khác, agent chỉ biết chúng nằm ở đâu.

| Rủi ro | Ảnh hưởng | Cách giảm |
| --- | --- | --- |
| Bản upload lệch với file local | Agent trả lời theo nội dung cũ | Cột "Đã upload" + bước upload lại trong quy trình; chỉ upload tài liệu ít đổi |
| Document Index không được cập nhật | Agent không tìm thấy tài liệu mới | Giao owner cho từng thư mục; nhắc trong digest hàng tuần |
| Đường dẫn `C:\` người khác không mở được | Tra cứu xong vẫn phải nhắn hỏi | Dùng ổ share nội bộ nếu có |
| Agent trả lời sai hoặc bịa | Quyết định dựa trên thông tin sai | Instructions bắt ghi nguồn; không tìm thấy thì nói rõ |
| Người dùng thiếu license M365 Copilot | Agent không đọc được SharePoint và file upload với người đó | Kiểm tra license nhóm thử trước; hỏi IT về usage billing nếu chưa đủ license |
| Người dùng vẫn nhắn riêng techlead | Intake không tập trung | Techlead trả lời tin nhắn riêng bằng cách chuyển sang agent |
| Người gửi chat xong nhưng quên nộp form | Yêu cầu không vào list, techlead không biết | Instructions bắt agent nhắc nộp form; khi lên Copilot Studio thì bỏ bước này |

Câu hỏi cần chốt trước tuần 1:

- [ ] Team có bao nhiêu người, ai sẽ chạy thử?
- [ ] Team đang dùng Jira, Azure DevOps hay chưa có công cụ quản lý task?
- [ ] Hiện có license M365 Copilot và Copilot Studio chưa, cho bao nhiêu người?
- [ ] TechDocs để trên máy techlead hay ổ share nội bộ?
- [ ] Danh sách hệ thống/dự án cho cột Hệ thống
