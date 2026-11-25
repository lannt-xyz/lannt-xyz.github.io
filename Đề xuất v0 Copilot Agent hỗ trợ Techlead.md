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

Hệ thống gồm 6 thành phần, tất cả đều có sẵn trong M365. Riêng file tài liệu nằm ở local.

| Thành phần | Vai trò | Nằm ở đâu |
| --- | --- | --- |
| Agent TechLead Assistant | Trò chuyện, hỏi đủ thông tin, tra trạng thái, tìm tài liệu | Copilot Studio, dùng trong Teams và M365 Copilot |
| List Tech Requests | Nguồn dữ liệu chính của mọi yêu cầu và trạng thái | Site SharePoint của team |
| List Document Index | Danh mục tài liệu: tên, loại, owner, đường dẫn local, phiên bản | Cùng site SharePoint |
| Power Automate flows | Tạo yêu cầu, gửi thẻ duyệt cho techlead, digest hằng ngày | Cloud |
| Thư mục TechDocs | Nơi lưu file thật | Máy techlead hoặc ổ share nội bộ |
| Knowledge upload | 10–20 tài liệu ổn định để agent đọc được nội dung | Upload thẳng từ local vào Copilot Studio |

## Luồng Intake

Mỗi yêu cầu đi qua 7 bước, từ lúc người gửi nhắn agent đến lúc techlead triage xong.

1. Người yêu cầu nhắn agent trong Teams, ví dụ "Tôi có yêu cầu mới", hoặc bấm gợi ý **Gửi yêu cầu**.
2. Agent hỏi lần lượt:
   - Tiêu đề ngắn
   - Loại: Feature / Bug / Tech debt / Hỗ trợ / Review / Khác
   - Mô tả và kết quả mong muốn (thế nào là xong)
   - Hệ thống hoặc dự án liên quan
   - Mức ưu tiên đề xuất và lý do
   - Deadline mong muốn
   - Đường dẫn tài liệu liên quan (nếu có)
3. Agent tóm tắt lại và hỏi xác nhận. Người gửi sửa được trước khi gửi.
4. Flow tạo item trong Tech Requests với trạng thái New và mã REQ-xxx, rồi báo mã cho người gửi.
5. Flow gửi thẻ Adaptive Card cho techlead trong Teams với 3 lựa chọn: Accept (kèm người phụ trách, ước lượng, ưu tiên chốt), Need info (kèm câu hỏi), Reject (kèm lý do).
6. Kết quả triage được ghi vào list, flow nhắn lại cho người gửi và người được giao.
7. Mỗi sáng 8:30, flow gửi digest cho techlead: yêu cầu mới chưa triage, việc quá hạn, việc đang Blocked.

Ngoài intake, agent trả lời các câu hỏi tra cứu từ list, ví dụ "REQ-012 tới đâu rồi?", "Tuần này An đang cầm những việc gì?", "Có bao nhiêu bug P1 đang mở?".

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

## Cấu hình agent

Agent dựng trong Copilot Studio, publish ra Teams và M365 Copilot, gồm 4 topic, 3 nguồn knowledge và 2 action.

### Instructions mẫu

```
Bạn là TechLead Assistant của team <tên team>. Nhiệm vụ:
1. Nhận yêu cầu mới và thu thập đủ thông tin trước khi tạo.
2. Trả lời trạng thái yêu cầu dựa trên list Tech Requests.
3. Giúp tìm tài liệu dựa trên Document Index và các tài liệu đã được cung cấp.

Quy tắc:
- Trả lời bằng tiếng Việt, ngắn gọn.
- Không tự đổi trạng thái, ưu tiên hay người phụ trách. Việc đó do techlead quyết.
- Yêu cầu thiếu mô tả hoặc kết quả mong muốn thì hỏi lại trước khi tạo.
- Khi trả lời từ tài liệu, luôn ghi tên tài liệu, mã DOC và đường dẫn.
- Nếu tài liệu chưa được upload, chỉ trả về đường dẫn và owner, không đoán nội dung.
- Không tìm thấy thì nói rõ là không tìm thấy và gợi ý hỏi techlead.
```

### Topics

| Topic | Câu kích hoạt ví dụ | Việc làm |
| --- | --- | --- |
| Gửi yêu cầu | "Tôi có yêu cầu mới", "Báo bug" | Hỏi 7 thông tin, xác nhận, gọi flow tạo yêu cầu |
| Tra trạng thái | "REQ-012 tới đâu rồi?" | Đọc list Tech Requests |
| Tìm tài liệu | "Tài liệu về retry policy ở đâu?" | Tìm trong Document Index và file đã upload |
| Tổng hợp tuần | "Tuần này team làm gì?" | Tóm tắt việc theo trạng thái và người phụ trách |

### Knowledge và action

- Knowledge: list Tech Requests, list Document Index ([SharePoint list làm knowledge source](https://www.microsoft.com/releasecommunications/api/v2/m365/566859)), và các file upload từ local.
- Action 1: flow **Tạo yêu cầu**, nhận dữ liệu từ topic Gửi yêu cầu, trả về mã REQ.
- Action 2: flow **Triage**, chạy khi techlead bấm nút trên Adaptive Card. Không gắn cho agent để agent không tự đổi trạng thái.

## Lộ trình triển khai

v0 cần 3 tuần. Các bước cải tiến sau đó làm theo phản hồi thực tế.

| Giai đoạn | Việc cần làm | Xong khi |
| --- | --- | --- |
| Tuần 1 | Tạo site SharePoint và 2 list; dựng thư mục TechDocs và quy tắc tên; nhập 20–30 tài liệu vào Document Index | Index có đủ tài liệu hay dùng |
| Tuần 2 | Tạo agent; topic Gửi yêu cầu; flow Tạo yêu cầu; Adaptive Card triage; upload 10 tài liệu đầu tiên | Một yêu cầu đi trọn 7 bước intake |
| Tuần 3 | Chạy thử với 3–5 người; thêm topic Tra trạng thái, Tìm tài liệu; digest 8:30 | Người dùng thử gửi yêu cầu qua agent thay vì nhắn riêng |
| Sau v0 | Chuyển TechDocs lên SharePoint/OneDrive để agent đọc toàn bộ nội dung; nối Jira/Azure DevOps nếu team dùng; thêm SLA theo ưu tiên; dashboard | Theo nhu cầu |

Chỉ số nên theo dõi từ tuần 3: số yêu cầu qua agent mỗi tuần, thời gian từ New tới triage, tỉ lệ câu hỏi tài liệu agent trả lời được.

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

Câu hỏi cần chốt trước tuần 1:

- [ ] Team có bao nhiêu người, ai sẽ chạy thử?
- [ ] Team đang dùng Jira, Azure DevOps hay chưa có công cụ quản lý task?
- [ ] Hiện có license M365 Copilot và Copilot Studio chưa, cho bao nhiêu người?
- [ ] TechDocs để trên máy techlead hay ổ share nội bộ?
- [ ] Danh sách hệ thống/dự án cho cột Hệ thống
