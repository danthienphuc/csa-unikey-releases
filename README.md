# CSA Unikey: tải về

Bộ gõ tiếng Việt tự sửa lỗi chính tả (tiếng Việt và tiếng Anh), chạy offline, cho **Windows** và **Linux (fcitx5)**.

👉 **[Tải bản mới nhất](https://github.com/danthienphuc/csa-unikey-releases/releases/latest)**

Bộ gõ tiếng Việt **tự sửa lỗi chính tả** khi gõ (tiếng Việt và tiếng Anh), chạy hoàn toàn offline. Có gõ tắt thông minh theo ngữ cảnh (đc → được / địa chỉ), giữ teencode (zậy, fải) và tự học từ bạn hay dùng.

## Windows

Tải **`CSA-Unikey-Setup.exe`** → mở → Next → Finish. Xong.

- Không cần quyền quản trị. Tự chạy cùng Windows.
- Biểu tượng **V** / **E** nằm ở khay hệ thống (góc dưới bên phải). Bấm vào biểu tượng hoặc nhấn **Alt+Z** để bật/tắt tiếng Việt. Chuột phải để mở menu: kiểu gõ Telex/VNI, tự sửa lỗi, gõ tắt...
- Tắt UniKey, EVKey hoặc OpenKey trước khi dùng, để hai bộ gõ không chạy cùng lúc.
- Windows SmartScreen có thể cảnh báo vì file chưa được ký số. Bấm **More info → Run anyway**.
- Bản không cần cài: `CSA-Unikey-portable-win64.zip`. Giải nén rồi chạy `csa-unikey.exe`.

## Linux (fcitx5)

Chọn file `.deb` đúng với hệ điều hành của bạn:

| Hệ điều hành | File |
|---|---|
| Debian 13 | `fcitx5-csa-unikey_trixie_amd64.deb` |
| Debian 12 | `fcitx5-csa-unikey_bookworm_amd64.deb` |
| Ubuntu 22.04 | `fcitx5-csa-unikey_jammy_amd64.deb` |
| Ubuntu 24.04 | `fcitx5-csa-unikey_noble_amd64.deb` |
| Ubuntu 25.10 | `fcitx5-csa-unikey_questing_amd64.deb` |

Bấm đúp vào file để cài, hoặc chạy lệnh:

```
sudo apt install ./fcitx5-csa-unikey_*_amd64.deb
```

Bộ cài tự làm hết các việc sau:
- bật dịch vụ gõ;
- chọn fcitx5 làm bộ gõ của hệ thống;
- thêm CSA Unikey vào danh sách bộ gõ;
- chuyển cài đặt cũ sang nếu bạn đang dùng Lotus (Lotus sẽ được gỡ tự động).

Nếu máy chưa từng dùng fcitx5, hãy **đăng xuất rồi đăng nhập lại** một lần.

## Mẹo

- Từ vừa bị sửa mà bạn không muốn: xoá nó đi rồi gõ lại y như cũ. Bộ gõ sẽ nhớ và không sửa từ đó nữa.
- Gõ tắt bung ra sai nghĩa: xoá đi rồi gõ lại chữ viết tắt, bộ gõ chuyển sang nghĩa khác.

---
Mã nguồn: GPL-3.0-or-later, dựa trên [fcitx5-lotus](https://github.com/LotusInputMethod/fcitx5-lotus) và bamboo-core. Dữ liệu ngôn ngữ: Leipzig Corpora Collection (CC BY 4.0), SymSpell (MIT), Wikipedia (CC BY-SA 4.0).
