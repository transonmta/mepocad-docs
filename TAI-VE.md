# Tải MepoCAD / Download

Phiên bản mới nhất: **3.6.10** — Windows 64-bit — **152 MB** (159.284.121 byte).

**Tải về (liên kết chính thức):** <https://mepocad.com/downloads/MepoCAD-3.6.10-win-x64.zip>
Trang tải về và ghi chú phát hành: <https://mepocad.com/tai-ve>

Kho này **không chứa** tệp cài đặt; chỉ tải từ mepocad.com.

## Kiểm tra tệp đã tải

Mở PowerShell trong thư mục chứa tệp và gõ:

```powershell
Get-FileHash MepoCAD-3.6.10-win-x64.zip -Algorithm SHA256
```

Kết quả phải **trùng hoàn toàn** với:

```
6C1AA2A129F617AEDC6231F154EB836EC6B20A309F97AEC025A1AD46CFAA3617
```

Nếu khác dù chỉ một ký tự, tệp đã hỏng khi tải hoặc không phải bản gốc — đừng chạy.

## Cách chạy

1. Giải nén tệp `.zip` vào một thư mục bất kỳ.
2. Chạy `MepoCAD.exe`; lần đầu mở, chọn ngôn ngữ.
3. Máy cần **.NET 8 Desktop Runtime**. Nếu thiếu, Windows sẽ hiện liên kết tải ở lần mở đầu tiên.
4. Bản này chưa ký số nên Windows SmartScreen có thể cảnh báo: chọn **More info → Run anyway** (sau khi đã đối chiếu mã SHA-256 ở trên).

---

## Download (English)

Latest version: **3.6.10** — Windows 64-bit — 152 MB (159,284,121 bytes).
Official link: <https://mepocad.com/downloads/MepoCAD-3.6.10-win-x64.zip> · Page with release notes: <https://mepocad.com/tai-ve>

SHA-256: `6C1AA2A129F617AEDC6231F154EB836EC6B20A309F97AEC025A1AD46CFAA3617` — check with `Get-FileHash MepoCAD-3.6.10-win-x64.zip -Algorithm SHA256`. Extract the zip, run `MepoCAD.exe`; requires the .NET 8 Desktop Runtime. The build is not code-signed yet, so SmartScreen may warn on first run. This repository does not host the installer.

Số liệu trong tệp này lấy từ <https://mepocad.com/cap-nhat.json>; xem [PHIEN-BAN.md](PHIEN-BAN.md).

© 2026 MEPOCAD. Bảo lưu mọi quyền.
