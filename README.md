<p align="center"><img src="logo.png" width="88" alt="Locaith"></p>
<h1 align="center">Locaith Shield</h1>
<p align="center">Lớp bảo vệ thứ hai cho máy tính, có AI Agent điều tra.<br>A second layer of protection for your computer, with an AI agent that investigates.</p>
<p align="center"><a href="https://github.com/locaith/locaith-shield/releases/latest"><b>Tải về / Download</b></a> · <a href="#tiếng-việt">Tiếng Việt</a> · <a href="#english">English</a></p>

![Locaith Shield](screenshots/vi-1-tong-quan.png)

## Tiếng Việt

Shield đứng cạnh Microsoft Defender và để mắt tới *hành vi*: chương trình lạ vừa chạy, tệp vừa tải về, tài liệu bị sửa hàng loạt, thứ gì muốn tự khởi động cùng máy.

**Điều làm Shield khác**

- **Tạm dừng trước, hỏi sau.** Chưa chắc thì Shield tạm dừng chương trình chứ không giết. Tệp bị cách ly được mã hoá và khôi phục lại nguyên vẹn bất cứ lúc nào. Shield không bao giờ tự xoá hẳn thứ gì.
- **Mã độc tống tiền: thử nhân quả.** Khi tài liệu bị mã hoá hàng loạt, Shield tạm dừng kẻ đáng ngờ rồi nhìn. Việc phá ngừng lại thì đúng là nó; vẫn tiếp tục thì Shield giữ thêm kẻ kế tiếp, cho tới khi yên. Xong thì thả những kẻ còn lại ra xem việc phá có quay lại không, nhờ vậy bắt được cả hai tiến trình phối hợp với nhau.
- **AI Agent trong dây cương.** AI điều tra trường hợp lưng chừng, chỉ được *nhìn* và *nêu ý kiến*. Luật cứng của Shield mới là bên quyết. Tệp nào có lời lẽ dụ dỗ AI thì AI mất quyền thả nó.
- **AI phải thi đỗ.** Anh/chị chọn AI nào cũng được: Claude, ChatGPT, Gemini, Grok, DeepSeek… bằng khoá của mình, hoặc AI chạy ngay trên máy qua Ollama, LM Studio. Nhưng AI nào cũng phải làm đúng 10 vụ mẫu trước. Trượt thì Shield không hỏi nó và chuyển thẳng cho anh/chị. Không có AI thì máy vẫn được bảo vệ.
- **Trí nhớ.** Nối với [Bio-Memory](https://apps.microsoft.com/detail/9PHGJL6DKKV5) để máy nhớ lâu dài về sức khỏe và an ninh của chính nó.
- **Tệp hỏng âm thầm.** Sổ dữ liệu phát hiện tệp bị hỏng do ổ đĩa sắp chết hoặc mất điện, trước khi anh/chị cần tới chúng.
- **Hậu lượng tử.** Khu cách ly và giấy phép dùng ML-KEM-768 và ML-DSA-65 kết hợp mật mã cổ điển. Có trang kiểm xem SSH, trình duyệt, VPN và trang web anh/chị dùng đã sẵn sàng chưa.

| Tệp chạy qua cổng soi | Vì sao Shield ra tay |
|---|---|
| ![Quét](screenshots/vi-quet.webp) | ![Sự cố](screenshots/vi-3-su-co.png) |
| **Chọn AI, hoặc bỏ qua** | **Khám sức khỏe máy** |
| ![Chọn AI](screenshots/vi-6-chon-ai.png) | ![Sức khỏe máy](screenshots/vi-4-suc-khoe.png) |

**Số đo của chính bản này** (Windows 11, tháng 12/2026)

| Phép thử | Kết quả |
|---|---|
| Diễn viên ghi đè 25 tài liệu mỗi giây | Bị dừng sau khoảng 0,25 giây, mất 7 trên 80 tệp |
| Cùng lúc có phần mềm lành ghi đĩa ầm ầm | Phần mềm lành vẫn chạy, đúng thủ phạm bị bắt |
| Hai tiến trình cùng mã hoá, mỗi giây 50 tài liệu | Bắt cả hai, mất chừng 25 đến 60 trên 800 tệp |
| Quét 20.720 tệp sạch của Windows và các phần mềm thật trên một máy đang dùng | Không báo nhầm tệp nào |
| Đứng canh khi máy rảnh | Khoảng 0,4 % CPU và 70 MB bộ nhớ (máy 12 luồng CPU, 680 tiến trình đang mở) |
| AI điều tra 18 vụ lưng chừng: qwen3.5:4b (3,4 GB, chạy trên máy) | Đúng 17, không sai nguy hiểm vụ nào |
| Cũng 18 vụ đó: qwen3.5:0.8b | Thả nhầm 9 mã độc, nên Shield không cho AI này quyết |

**Xin nói thẳng.** Shield *không thay thế* phần mềm diệt virus của anh/chị. Shield chạy ở quyền người dùng nên thấy chương trình trong vòng 0,25 giây *sau khi* nó chạy, không chặn được trước lệnh đầu tiên, và có thể không dừng được mã độc đã chiếm quyền quản trị. Bản này chưa được phòng lab độc lập nào kiểm định, nên chúng tôi không công bố tỉ lệ phát hiện. Hãy giữ Defender bật và sao lưu dữ liệu.

**Giá.** Free bảo vệ đầy đủ, không giới hạn thời gian. Plus và Pro thêm số máy, lượt AI và tiện ích; lớp bảo vệ ở mọi gói là như nhau.

**Cài đặt**

| Hệ điều hành | Tệp |
|---|---|
| Windows 10 (1809) trở lên, Windows 11 | `LocaithShield-…-windows-x64-setup.exe` |
| Ubuntu 22.04, Debian 12 trở lên | `locaith-shield-…-linux-x64.deb` |
| Linux khác | `LocaithShield-…-linux-x64.AppImage` |
| Chỉ dùng dòng lệnh | `locaith-shield-cli-…` |
| macOS | Chưa phát hành: còn chờ thử trên máy Mac thật và công chứng của Apple |

Bản cài cho Windows chưa có chữ ký số nên SmartScreen sẽ hỏi: chọn «Thông tin thêm» rồi «Vẫn chạy». Muốn chắc tệp còn nguyên, so mã trong `SHA256SUMS.txt` bằng lệnh `Get-FileHash`.

Bản này được thử trên Windows 11, Ubuntu 22.04, Debian 12 và Fedora 42 (AppImage). Trên Linux, trước khi gỡ hãy chạy `locaith-shield-app --cleanup` để dọn tệp mồi trong thư mục của anh/chị; trên Windows trình gỡ cài đặt tự làm việc này.

**Thử ngay.** Cài xong, bấm «Thử xem Shield làm việc»: Shield đặt một tệp vô hại vào thư mục tải về rồi tự bắt nó cho anh/chị xem.

Kho này chỉ chứa bản cài đặt. Báo lỗ hổng bảo mật: mở [security advisory](https://github.com/locaith/locaith-shield/security/advisories/new) riêng tư. [Quyền riêng tư](PRIVACY.md) · [Giấy phép sử dụng](LICENSE.md) · [Giấy phép bên thứ ba](THIRD-PARTY.md)

## English

![Locaith Shield](screenshots/en-2-cho-quyet.png)

Shield stands next to Microsoft Defender and watches *behaviour*: programs that just started, files that just arrived, documents changed in bulk, and anything that wants to start with your computer.

**What makes it different**

- **Pause first, ask later.** When unsure, Shield pauses a program instead of killing it. Quarantined files are encrypted and can be restored intact. Shield never permanently deletes anything on its own.
- **Ransomware: a causal test.** When documents are being encrypted in bulk, Shield pauses the likeliest culprit and watches. If the damage stops, that was it. If it goes on, the next one is paused as well, until things go quiet. Then the others are released to see whether it starts again, which is how two processes working together are both caught.
- **An AI agent on a harness.** The AI investigates uncertain cases. It may only *look* and *give an opinion*; Shield's fixed rules decide. If a file contains text meant to manipulate an AI, the AI loses the right to release it.
- **The AI has to pass an exam.** Bring any AI: Claude, ChatGPT, Gemini, Grok, DeepSeek and others with your own key, or a model on your own computer through Ollama or LM Studio. Each one must first get ten sample cases right. If it fails, Shield does not consult it and asks you instead. Without an AI you are still protected.
- **Memory.** Connect [Bio-Memory](https://apps.microsoft.com/detail/9PHGJL6DKKV5) and your computer remembers its own health and safety over time.
- **Silent file damage.** The data ledger notices files corrupted by a dying drive or a power cut before you need them.
- **Post-quantum.** Quarantine and licences use ML-KEM-768 and ML-DSA-65 combined with classical cryptography. A check-up page shows whether your SSH, browsers, VPN and websites are ready.

| Files pass through the gate | Why Shield stepped in |
|---|---|
| ![Scan](screenshots/en-quet.webp) | ![Incident](screenshots/en-3-su-co.png) |
| **Choose an AI, or skip it** | **Computer health** |
| ![Choose an AI](screenshots/en-6-chon-ai.png) | ![Health](screenshots/en-4-suc-khoe.png) |

**Measured on this release** (Windows 11, December 2026)

| Test | Result |
|---|---|
| A stand-in overwriting 25 documents per second | Stopped after about 0.25 s, 7 of 80 files lost |
| The same, with innocent programs writing heavily | The innocent programs kept running; the right one was caught |
| Two processes encrypting together, 50 documents per second | Both caught, about 25 to 60 of 800 files lost |
| 20,720 clean files from Windows and real programs on a computer in daily use | No false alarms |
| On watch while the computer is idle | About 0.4% CPU and 70 MB of memory (12 CPU threads, 680 processes running) |
| AI analyst on 18 uncertain cases: qwen3.5:4b (3.4 GB, on this computer) | 17 right, no dangerous mistakes |
| The same 18 cases: qwen3.5:0.8b | Released 9 malware samples, so Shield does not let it decide |

**Plainly put.** Shield does *not* replace your antivirus. It runs with normal user rights, so it sees a program within 0.25 s *after* it starts, cannot block it before its first instruction, and may be unable to stop malware that already has administrator rights. No independent lab has tested this release, so we publish no detection rate. Keep Defender on and keep backups.

**Price.** Free gives full protection with no time limit. Plus and Pro add computers, AI use and conveniences; protection is the same on every plan.

**Install**

| System | File |
|---|---|
| Windows 10 (1809) or later, Windows 11 | `LocaithShield-…-windows-x64-setup.exe` |
| Ubuntu 22.04, Debian 12 or later | `locaith-shield-…-linux-x64.deb` |
| Other Linux | `LocaithShield-…-linux-x64.AppImage` |
| Command line only | `locaith-shield-cli-…` |
| macOS | Not released yet: it still needs testing on a real Mac and notarization by Apple |

The Windows installer is not code-signed yet, so SmartScreen will ask: choose «More info», then «Run anyway». To check that a file is intact, compare it with `SHA256SUMS.txt` using `Get-FileHash`.

Tested on Windows 11, Ubuntu 22.04, Debian 12 and Fedora 42 (AppImage). On Linux, run `locaith-shield-app --cleanup` before removing the package to clear the decoy files from your folders; the Windows uninstaller does this for you.

This repository holds installers only. Report security issues through a private [security advisory](https://github.com/locaith/locaith-shield/security/advisories/new). [Privacy](PRIVACY.md) · [Licence](LICENSE.md) · [Third-party licences](THIRD-PARTY.md)
