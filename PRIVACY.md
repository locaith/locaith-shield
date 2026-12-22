# Quyền riêng tư của Locaith Shield

Hiệu lực từ 23/12/2026. Người phát hành: Locaith AI, locaith.com.

**Nói ngắn:** Shield làm việc ngay trên máy anh/chị. Không có tài khoản bắt buộc, không quảng cáo, không gửi số liệu sử dụng về Locaith. Dữ liệu chỉ rời khỏi máy trong ba trường hợp dưới đây, và trường hợp nào cũng do anh/chị bật.

## Dữ liệu nằm trên máy

Nhật ký, sự cố, khu cách ly, dấu vân tay tệp trong «Sổ dữ liệu», số đo sức khỏe máy, cài đặt, email và số điện thoại anh/chị nhập. Khoá API và giấy phép được mã hoá bằng kho khoá của hệ điều hành. Tệp cách ly được mã hoá bằng mật mã lai hậu lượng tử. Muốn xoá hết: khi gỡ trên Windows thì chọn ô xoá dữ liệu ứng dụng; trên Linux và macOS thì gỡ rồi xoá thư mục dữ liệu (đường dẫn ở cuối trang Cài đặt).

## Khi nào dữ liệu rời khỏi máy

1. **Anh/chị chọn một AI ở ngoài máy** (Claude, ChatGPT, Gemini…) bằng khoá API của mình. Khi có vụ lưng chừng, Shield gửi cho hãng AI đó: tên và đường dẫn tệp, dòng lệnh, mã băm, các dấu hiệu tìm thấy, địa chỉ mạng mà chương trình đang nối tới, và vài chuỗi chữ đọc được *trong chương trình bị nghi*. Tên người dùng, tên máy, email, số điện thoại và khoá bí mật bị che trước khi gửi. **Nội dung tài liệu của anh/chị không bao giờ được gửi.** Khi dùng Trợ lý, câu hỏi và bản tóm tắt tình trạng máy được gửi. Việc hãng AI xử lý dữ liệu theo chính sách của hãng đó. Chọn AI chạy trên máy thì không có gì rời khỏi máy; mô hình Ollama có đuôi «cloud» chạy ở máy chủ của Ollama và được ghi rõ như vậy. Lúc mới chọn, AI phải làm bài sát hạch: Shield gửi cho nó 10 vụ mẫu soạn sẵn, không có dữ liệu nào của anh/chị trong đó.
2. **Anh/chị mua gói.** Email, số điện thoại (nếu có), một mã máy đã băm và tên máy được gửi tới máy chủ của Locaith để cấp và kiểm giấy phép. Tiền chuyển qua ngân hàng; đơn vị báo tiền vào là SePay. Shield không nhìn thấy và không lưu thông tin tài khoản ngân hàng của anh/chị.
3. **Anh/chị kiểm một trang web** ở mục Hậu lượng tử: Shield kết nối tới đúng trang đó.

**Cập nhật luật.** Mỗi ngày một lần, Shield tải về từ kho phát hành công khai của Locaith trên GitHub một tệp nhỏ cho biết có luật mới hay bản mới không. Shield không gửi kèm mã máy, email hay bất cứ thông tin nào về anh/chị; GitHub thấy địa chỉ mạng của máy như với mọi lượt tải tệp. Tắt được trong Cài đặt.

Nếu anh/chị nối Bio-Memory, Shield ghi sự cố, sức khỏe máy theo ngày và quyết định của anh/chị vào kho Bio-Memory **trên máy này**. AI nào được anh/chị nối với Bio-Memory thì đọc được những điều đó. Shield chỉ đọc lại những gì chính nó đã ghi.

## Liên hệ

Locaith chỉ liên hệ để cảnh báo an ninh khi anh/chị đánh dấu đồng ý, và bỏ đánh dấu lúc nào cũng được.

## Quyền của anh/chị

Xem, sửa, xoá email và số điện thoại trong Cài đặt. Với dữ liệu mua gói trên máy chủ, gửi yêu cầu xem, sửa hoặc xoá qua trang liên hệ ở locaith.com; Locaith trả lời theo Luật Bảo vệ dữ liệu cá nhân. Hồ sơ thanh toán được giữ theo thời hạn luật kế toán.

---

# Locaith Shield privacy policy

Effective 23 December 2026. Publisher: Locaith AI, locaith.com.

**In short:** Shield works on your computer. No account is required, there are no ads, and no usage data is sent to Locaith. Data leaves your computer only in the three cases below, each of which you switch on yourself.

**Kept on your computer:** the log, incidents, quarantine, file fingerprints, health readings, settings, and the email and phone number you enter. API keys and licences are encrypted with your operating system's key store. Quarantined files are encrypted with hybrid post-quantum cryptography.

**When data leaves your computer**

1. **You choose an AI outside this computer** (Claude, ChatGPT, Gemini and others) with your own API key. For uncertain cases Shield sends that provider file names and paths, command lines, hashes, the signs it found, network addresses the program is connected to, and some readable text *from the suspicious program*. Your user name, computer name, email addresses, phone numbers and secrets are hidden first. **The contents of your documents are never sent.** When you use the Assistant, your question and a summary of this computer's state are sent. The provider handles that data under its own policy. With an AI that runs on this computer, nothing leaves it; Ollama models tagged «cloud» run on Ollama's servers and are labelled so. When you first choose an AI it takes an exam: Shield sends it ten prepared sample cases that contain none of your data.
2. **You buy a plan.** Your email, phone number (if given), a hashed device identifier and the device name go to Locaith's server to issue and check your licence. You pay by bank transfer; SePay notifies us of the payment. Shield never sees or stores your bank details.
3. **You check a website** on the Post-quantum page: Shield connects to that site.

**Rule updates.** Once a day Shield downloads a small file from Locaith's public releases on GitHub that says whether there are new rules or a new version. It sends no device identifier, email or other information about you; GitHub sees your network address, as with any download. You can turn this off in Settings.

If you connect Bio-Memory, Shield writes incidents, daily health and your decisions to the Bio-Memory store **on this computer**. AI apps you connect to Bio-Memory can read them. Shield reads back only what it wrote.

**Contact and your rights.** Locaith contacts you about security alerts only if you tick the box, and you can untick it at any time. View, change or delete your email and phone in Settings. For purchase data held on our server, send a request through the contact page at locaith.com. Payment records are kept for as long as accounting law requires.
