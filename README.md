> **SenMint (`minhmoi07/ngosen-personal-mint`)**
>
> Bản cá nhân tách hoàn toàn khỏi repo gốc `ngosen/ngosen` (đóng băng từ `1.21.0`, build offline từ `bamboo-rs/vendor/`, không thêm/không cập nhật từ repo APT gốc).
>
> - Đổi tên hiển thị thành **SenMint** và dùng logo hoa sen xanh mint mới.
> - Ẩn thông báo nổi khi bấm phím chuyển Anh/Việt.
> - Mặc định tắt các cơ chế tự sửa/học chữ (`FixMisspellings`, `LearnDiacritics`, `RetypeAfterSwitch`, `RetoneSelection`, `LockWordModifier`). Vẫn bật `AutoNonVnRestore` (giữ nguyên từ tiếng Anh như `codex`) và `RawWordAfterSlash` (gõ lệnh/đường dẫn bắt đầu bằng `/`).
>
> Cài đặt bản `fcitx5` trên Linux Mint / Ubuntu / Debian:
> ```bash
> curl -fsSL https://raw.githubusercontent.com/minhmoi07/ngosen-personal-mint/main/install.sh | bash -s -- --fcitx5
> ```

---

<div align="center">

<img src="data/icons/hicolor/scalable/apps/io.github.ngosen.NgoSen.Settings.svg" alt="Logo SenMint" width="128">

# SenMint

**Bộ gõ tiếng Việt cho Linux — mượt mà, tự nhiên như UniKey trên Windows.**

[![Release](https://img.shields.io/github/v/release/minhmoi07/ngosen-personal-mint?label=version&color=1f6e5c)](https://github.com/minhmoi07/ngosen-personal-mint/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-1f6e5c)](LICENSE)
[![fcitx5](https://img.shields.io/badge/fcitx5-Linux%20Mint%20%C2%B7%20Ubuntu%20%C2%B7%20Debian-c9a96e)](#cai-dat)

[Cài đặt](#cai-dat) · [Tính năng](#tinh-nang) · [Khắc phục sự cố](#khac-phuc-su-co) · [CHANGELOG](CHANGELOG.md) · [Báo lỗi](https://github.com/minhmoi07/ngosen-personal-mint/issues)

</div>

---

Bản cá nhân này chỉ dùng **fcitx5**, đã tách khỏi repo gốc `ngosen/ngosen` và đóng băng từ bản `1.21.0`. Lõi gõ tiếng Việt, từ điển và phím tắt được giữ nguyên.

Cửa sổ cài đặt tự đổi theo giao diện máy (**GTK** trên GNOME/Cinnamon/Xfce, **Qt** trên KDE và các desktop khác), hỗ trợ sáng/tối, lưu ngay và có nút Hoàn tác.

<table>
  <tr>
    <th>Bản GTK trên GNOME</th>
    <th>Bản Qt trên KDE Plasma</th>
  </tr>
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-gtk-dark.png">
        <img alt="Cửa sổ cài đặt Ngó Sen bản GTK, trang Gõ chữ, trên GNOME" src="docs/screenshots/settings-gtk-light.png">
      </picture>
    </td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-dark.png">
        <img alt="Cửa sổ cài đặt Ngó Sen bản Qt, trang Gõ chữ, trên KDE Plasma" src="docs/screenshots/settings-light.png">
      </picture>
    </td>
  </tr>
</table>

## Mục lục

- [✨ Tính năng nổi bật](#tinh-nang)
- [💡 Nên chọn chế độ gõ nào?](#che-do-go)
- [📦 Cài đặt](#cai-dat)
- [🛠️ Thiết lập sau khi cài](#thiet-lap)
- [🔍 Khắc phục sự cố](#khac-phuc-su-co)
- [🗑️ Gỡ cài đặt](#go-cai-dat)
- [🏛️ Nguồn gốc & ghi công](#nguon-goc)
- [English](#english)

<a id="tinh-nang"></a>

## ✨ Tính năng nổi bật

### 1. Gõ tự nhiên & ít phải sửa lỗi
- **Gõ thẳng không gạch chân (Gõ Sen):** Chữ đi thẳng vào app ngay khi gõ; thanh địa chỉ và ô tìm kiếm hiện gợi ý tức thì.
- **Nhận diện tiếng Anh & lệnh:** Từ không thể thành tiếng Việt hoặc đường dẫn bắt đầu bằng `/` (`/cost`, `cd /usr/share`) sẽ giữ nguyên phím đã gõ (độ chính xác trên 9.884 từ tiếng Anh phổ biến: **94,3%** ngay khi gõ, **97,5%** sau phím Space). Từ tiếng Anh rất hay gặp mà trùng phím với một chữ Việt hiếm cũng giữ nguyên (`is`, `of`, `now`); muốn chữ Việt đó thì xoá phím cuối rồi gõ lại (`is` ⌫ `s` → `í`). Ngay sau một từ tiếng Anh, từ như `this`, `has`, `last` cũng giữ nguyên (`I think this`). Tên viết hoa ở giữa câu như `Mary`, `Luis` cũng giữ nguyên. Muốn giữ từ trùng cách gõ Việt khác thì gõ đúp dấu (`thiss` → `this`).
- **Gõ thừa phím vẫn giữ dấu:** `dduowjcd` + Space → `được`, `coongty` + Space → `công ty`, `nhuwg` + Space → `nhưng`. Bấm `Backspace` ngay sau đó để lấy lại chữ gốc.
- **Phím chuyển Anh/Việt (`Ctrl + Shift`):** Cài mới bật sẵn tiếng Việt, đổi toàn hệ thống cùng lúc. Muốn nhớ riêng từng app, vào **Theo từng app → Phím chuyển áp dụng cho** và chọn **Từng app**.
- **Phím chốt chữ (`Ctrl`):** Bấm rồi thả `Ctrl` để giữ nguyên từ đang gõ, không tự sửa hay bung gõ tắt. Bấm tiếp ở chế độ Gõ Sen để đổi qua lại giữa chữ có dấu và phím gốc (`tieengs` ↔ `tiếng`).

### 2. Cứu chữ, cứu dấu & chuyển mã
- **Cứu chữ:** Quên bật tiếng Việt và lỡ gõ `tieengs vieetj`? Bấm phím chuyển sang tiếng Việt, chữ tự đổi thành `tiếng việt` (`Tab`/`Esc` để hoàn tác). Không ghi nhớ gì trong ô mật khẩu.
- **Cứu dấu:** Bôi đen từ rồi bấm phím dấu để đổi dấu (`nhanh` + `s` → `nhánh`). Ở chế độ Gõ Sen, chỉ cần bấm chuột ngay sau từ (`nhanh|` + `s`).
- **Chuyển mã nhanh:** Bôi đen chữ bảng mã cũ (TCVN3, VNI…) rồi bấm phím tắt để đổi sang Unicode (hỗ trợ đổi hoa/thường, bỏ dấu). Cấu hình tại trang **Chuyển mã**.

### 3. Thông minh & tiện lợi khi chat, làm việc
- **Menu riêng cho từng app (phím `` ` ``):** Mở ngay cạnh con trỏ để chọn nhanh **Gõ Sen (1)**, **Gạch chân (q)**, **Tắt (e)**, bật **Teencode (t)**, **Vim mode (v)** (cho nvim, Claude Code) hoặc **Ký hiệu LaTeX (l)**. Ba mục bật thêm này ẩn sẵn; muốn dùng thì bật cho app ở trang **Theo từng app**. Trang này cũng cho phép chọn riêng **Kiểu gõ** và **Bảng mã** cho từng app.
- **Chữ viết tắt khi chat (tắt sẵn):** Ở trang **Gõ nhanh**, bấm **Viết tắt chat có sẵn…** để xem từng chữ, bỏ tích chữ không muốn rồi bật, sau đó gõ `ko`, `dc`, `cviec` tự ra `không`, `được`, `công việc`. Không bung trong terminal, ô mật khẩu hay ô địa chỉ. Tắt từng chữ hoặc thêm/nhập file gõ tắt (từ UniKey, EVKey, ibus-bamboo) ở cùng trang.
- **Gõ tắt cả khi đổi sang tiếng Anh:** Đổi sang tiếng Anh bằng phím đổi Anh/Việt thì gõ tắt của bạn vẫn bung (`ko` → `không`), trừ trong terminal và app đặt **Tắt** ở menu `` ` ``. Trình soạn code như VS Code cũng không bung, vì không phân biệt được ô soạn với terminal bên trong nó. Ai đã dùng Ngó Sen từ trước giữ nguyên như cũ.
- **Gõ ngắn (tắt sẵn, Telex và VNI):** Bật ở trang **Gõ nhanh** để bớt phím: `khoog` → `không`, `zuowcj` → `được`. Gõ đủ chữ vẫn ra đúng; vài từ tiếng Anh đổi theo, như `log` → `long`.
- **Sửa chữ gõ sai (tắt sẵn khi cài mới, bật ở Gõ chữ → Sửa lỗi gõ):** Tự sửa các lỗi trượt phím (`xem phmi` → `xem phim`, `tôi gõ phmis` → `tôi gõ phím`, `retne` → `trên`). Bấm `Backspace` ngay sau Space để hoàn tác nếu sửa nhầm.
- **Đoán dấu (tắt sẵn):** Bật trong **Nâng cao → Sửa chữ** để gõ không dấu vẫn ra dấu (`toi di hoc` → `toi đi học`). Hỗ trợ danh sách 15.170 tên riêng (Wikidata).
- **Trang "Kiểm tra máy":** Tự rà soát lỗi thiết lập của desktop và có nút sửa nhanh từng lỗi.

<a id="doan-chu-hoc-gi"></a>

<details>
<summary><b>🔒 Chi tiết về việc "Ngó Sen học gì" và quyền riêng tư</b></summary>

Ngó Sen học cục bộ trên máy bạn để đoán dấu/sửa lỗi sát cách viết hơn (bật sẵn, tắt được ở **Gõ chữ → Học**). **Không gửi bất kỳ dữ liệu nào đi đâu.**

- **Học gì:** Các cụm 1–3 từ bạn tự gõ có dấu, chữ bạn bấm Backspace trả lại 2 lần sau khi máy đoán sai, và (khi bật **Sửa chữ gõ sai**) tên riêng/từ không dấu Ngó Sen chưa biết (hoặc chữ hiếm gặp không ghép thành một âm tiết, như `phuongnam`) mà bạn gõ rồi để yên 2 lần, chỉ chữ dài 2–10 chữ cái a–z. Không học gõ tắt.
- **Không học:** Ô mật khẩu, ô riêng tư, hoặc terminal (trừ khi bạn đã bật **Đoán cả trong terminal** ở version trước). Riêng chữ bạn gõ đè để sửa thì vẫn được học trong terminal khi bật **Cả trong terminal, kèm sửa phím gõ nhầm** ở trang **Gõ nhanh**.
- **Nơi lưu:** Dạng văn bản thường (chỉ bạn đọc được) tại `~/.local/share/ngosen/` (`learned-diacritics`, `.recent`, `.corrections`, `my-words`, `kept-chat-shorthand`).
- **Tự phai dần:** Từ không có trong từ điển chuẩn sẽ giảm điểm và tự biến mất nếu bạn lâu không dùng nữa.
- **Toàn quyền kiểm soát:** Trong **Gõ chữ → Học**, bạn có thể xem danh sách, **Quên** từng chữ không có hoặc hiếm gặp trong từ điển chuẩn, **Quên hết…**, thêm **Chữ của tôi** (không bao giờ phai), hoặc sao lưu/khôi phục ra tệp.

</details>

Chi tiết từng phiên bản xem tại [CHANGELOG.md](CHANGELOG.md).

<a id="che-do-go"></a>

## 💡 Nên chọn chế độ gõ nào?

1. **Gõ Sen (khuyên dùng):** Gõ thẳng không gạch chân, tự thích ứng với trình duyệt, terminal, Zalo, LibreOffice.
2. **Gạch chân (Preedit):** Giữ từ đang gõ trong vùng gạch chân trước khi chốt vào app.

> [!TIP]
> Vào cài đặt Ngó Sen → **Nâng cao → Chế độ và bảng mã** → chọn **Gõ Sen**. Kiểu gõ **Telex** được dùng và test hằng ngày (VNI và các kiểu khác vẫn hỗ trợ).

<a id="cai-dat"></a>
<a id="cài"></a>

## 📦 Cài đặt

<a id="cai-tu-dong"></a>

Hỗ trợ Linux Mint 22+ / Ubuntu 24.04+ (`noble`), Ubuntu 26.04 (`resolute`), LMDE 6 / Debian 12 (`bookworm`) và LMDE 7 / Debian 13 (`trixie`), kiến trúc `amd64`.

```bash
curl -fsSL https://raw.githubusercontent.com/minhmoi07/ngosen-personal-mint/main/install.sh | bash -s -- --fcitx5
```

Lệnh này chỉ tải gói `.deb` và `SHA256SUMS` từ [release mới nhất của repo này](https://github.com/minhmoi07/ngosen-personal-mint/releases/latest), kiểm tra mã SHA-256, hỏi xác nhận rồi thiết lập theo desktop bạn đang dùng.

- **Tự gỡ nguồn APT gốc:** Nếu máy từng cài từ repo `ngosen/ngosen` gốc (`ngosen.github.io`), script sẽ tự gỡ nguồn đó trước khi cài để hệ thống không tự cập nhật ngoài ý muốn.
- **Không tự đăng ký repo APT:** Bản cá nhân giữ nguyên phiên bản cho tới khi bạn tự chạy lại lệnh cài từ repo này.
- **Giữ nguyên cấu hình cũ:** Cài đè không làm mất cấu hình trong `~/.config/fcitx5`.
- **Chỉ hỗ trợ `--fcitx5`:** Đã tắt `--ibus` để không tải từ `ngosen/ibus-ngosen`.

> **Tuỳ chọn thêm:**
> - Máy không cần cửa sổ cài đặt: thêm `--no-settings-window` vào cuối lệnh.
> - Tự thiết lập desktop: thêm `--no-setup` vào cuối lệnh.

<details>
<summary>Lệnh cài tự động làm gì trên từng desktop?</summary>

- **GNOME:** Đặt fcitx5 thay IBus, bật extension sửa lỗi gõ và thêm [Input Method Panel](https://extensions.gnome.org/extension/261/) (để menu hiện đúng chỗ và có icon khay).
- **KDE Plasma (Wayland):** Chọn fcitx5 tại *System Settings → Virtual Keyboard* (tự đặt `QT_IM_MODULE=fcitx` riêng cho WPS Office nếu có).
- **Xfce, Cinnamon, MATE (X11, Debian/Ubuntu/Mint):** Dùng `im-config` đặt fcitx5 làm bộ gõ.
- **Sway, Hyprland, niri:** Chạy lệnh từ terminal trong phiên desktop để dùng ngay không cần đăng xuất; lệnh sẽ in ra dòng cần dán vào config để tự chạy ở lần đăng nhập sau.

</details>

<a id="cai-bang-tay"></a>

### Tự biên dịch từ mã nguồn

Hướng dẫn tự build offline từ `bamboo-rs/vendor/` xem tại [TU-DUNG.md](TU-DUNG.md).

<a id="thiet-lap"></a>
<a id="thiết-lập-sau-khi-cài-package"></a>
<a id="khong-cua-so-cai-dat"></a>
<a id="them-bang-tay"></a>

## 🛠️ Thiết lập sau khi cài

*(Chỉ cần làm nếu bạn cài qua trình quản lý gói, tải file rời, hoặc dùng `--no-setup`.)*

1. **Thêm bộ gõ:** Mở `fcitx5-configtool` → tab bộ gõ → thêm **Ngó Sen**. (Không có GUI? Chỉnh file `~/.config/fcitx5/profile` theo [hướng dẫn thêm bằng tay](TU-DUNG.md#them-bang-tay) hoặc chạy `ngosen-check`).
2. **Thiết lập theo desktop:**
   - **GNOME:** Cài [Input Method Panel](https://extensions.gnome.org/extension/261/), chạy khối lệnh dưới rồi đăng xuất/đăng nhập lại và bật extension sửa lỗi gõ (`gnome-extensions enable forward-keys@ngosen.github.io`):
     ```sh
     mkdir -p ~/.config/autostart ~/.config/environment.d
     [ -e /etc/xdg/autostart/org.fcitx.Fcitx5.desktop ] || cp /usr/share/applications/org.fcitx.Fcitx5.desktop ~/.config/autostart/
     printf 'GTK_IM_MODULE=fcitx\nQT_IM_MODULE=fcitx\nXMODIFIERS=@im=fcitx\nSDL_IM_MODULE=fcitx\n' > ~/.config/environment.d/90-ngosen.conf
     systemctl --user set-environment GTK_IM_MODULE=fcitx QT_IM_MODULE=fcitx XMODIFIERS=@im=fcitx SDL_IM_MODULE=fcitx
     ```
   - **KDE Plasma (Wayland):** *System Settings → Virtual Keyboard → Fcitx 5*, rồi đăng xuất/đăng nhập lại. (Nếu cần gõ app XWayland cũ, thêm `echo 'XMODIFIERS=@im=fcitx' > ~/.config/environment.d/90-ngosen.conf`).
   - **Xfce, Cinnamon, MATE (Debian/Ubuntu/Mint):** Chạy `im-config -n fcitx5` rồi đăng xuất/đăng nhập lại.
3. **Khởi động lại bộ gõ:** Chạy `fcitx5 -rd` (trên KDE Wayland hãy đăng xuất/đăng nhập lại).
4. **Kiểm tra:** Mở `fcitx5-ngosen-settings` (trang **Kiểm tra máy**) hoặc chạy `ngosen-check`.

<a id="khac-phuc-su-co"></a>
<a id="lỗi-thường-gặp"></a>
<a id="gnome-extension"></a>
<a id="gnome-extension-sửa-lỗi-gõ"></a>
<a id="ubuntu-2604-extension-sửa-lỗi-gõ"></a>
<a id="gnome-mất-phím-hoặc-không-nhớ-chế-độ-gõ-theo-app"></a>

## 🔍 Khắc phục sự cố

| Vấn đề | Cách khắc phục |
| :--- | :--- |
| **GNOME mất phím / không nhớ chế độ theo app** | Bật extension đi kèm: `gnome-extensions enable forward-keys@ngosen.github.io` (bắt buộc trên GNOME 50.0–50.3). |
| **Gạch chân mất chữ khi bấm chuột** (Chromium/Electron trên GNOME Wayland, app GTK qua ibus X11) | Do lỗi fcitx5 ≤ 5.1.19. Chuyển sang chế độ **Gõ Sen** hoặc gõ xong từ bằng phím cách trước khi bấm chuột. |
| **Firefox không gợi ý URL khi đang gõ Gạch chân** | Dùng **Gõ Sen**, hoặc mở `about:config` đặt `browser.urlbar.keepPanelOpenDuringImeComposition = true`. |
| **LibreOffice trên KDE Wayland lặp chữ khi bấm chuột** | Dùng **Gõ Sen**, hoặc ép LibreOffice chạy qua module Qt (`QT_IM_MODULE=fcitx`, cần gói `fcitx5-frontend-qt6` / `fcitx5-qt6`). |
| **VS Code trên Ubuntu gõ ra Telex thô** | Gỡ bản Snap, cài bản `.deb` từ Microsoft hoặc Flatpak. (Nếu buộc dùng Snap, đặt `GTK_IM_MODULE=xim XMODIFIERS=@im=fcitx` trong file `.desktop`.) |

**Gặp lỗi khác?** Báo tại [Issues](https://github.com/minhmoi07/ngosen-personal-mint/issues).

<details>
<summary>Dùng AI để chẩn đoán lỗi hoặc hỏi cách dùng</summary>

- **Sửa lỗi:** *"Đọc `https://github.com/minhmoi07/ngosen-personal-mint/blob/main/docs/ai-help.md` rồi giúp tôi sửa lỗi gõ Ngó Sen."*
- **Hỏi cách dùng:** *"Đọc `https://github.com/minhmoi07/ngosen-personal-mint/blob/main/docs/ai-guide.md`."*

</details>

<a id="go-cai-dat"></a>

## 🗑️ Gỡ cài đặt

Gỡ tự động (hỏi xác nhận và khôi phục thiết lập desktop):
```bash
curl -fsSL https://raw.githubusercontent.com/minhmoi07/ngosen-personal-mint/main/install.sh | bash -s -- --uninstall
```

Hoặc gỡ thủ công (`sudo apt remove fcitx5-ngosen`) rồi chạy `fcitx5 -rd`. Cấu hình được giữ lại ở `~/.config/fcitx5/conf/ngosen*.conf`.

<a id="nguon-goc"></a>

## 🏛️ Nguồn gốc & ghi công

- Dựa trên mã nguồn của [fcitx5-lotus](https://github.com/LotusInputMethod/fcitx5-lotus) và [VMK](https://github.com/thanhpy2009/VMK) (giấy phép **GPL-3.0-or-later**).
- Lõi chuyển đổi Telex/VNI là bản Rust [bamboo-core](https://github.com/bamboo-vi/bamboo-core) của [@nguyen10t2](https://github.com/nguyen10t2), port từ bản Go [bamboo-core](https://github.com/BambooEngine/bamboo-core) của [@t1ld3x](https://github.com/t1ld3x) (giấy phép **MIT**).
- Danh sách từ tiếng Anh từ [SCOWL](https://wordlist.aspell.net) (Kevin Atkinson). Bảng đếm cụm từ Đoán dấu từ [Tim Sen](https://github.com/ngosen/timsen) (Wikipedia tiếng Việt CC BY-SA 4.0 & FineWeb-2 ODC-By 1.0). Các từ tiếng Anh hay gặp được chọn theo số đếm từ [FineWeb](https://huggingface.co/datasets/HuggingFaceFW/fineweb) (ODC-By 1.0).
- Danh sách chính tả tiếng Việt do Ngó Sen lập, dựa trên số đếm từ [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) (ODC-By 1.0) và quy tắc chính tả.
- Issue/PR trước 10/10/2026 lưu tại [ngosen/ngosen-fork-archive](https://github.com/ngosen/ngosen-fork-archive).

> **Khi tái sử dụng mã hoặc ý tưởng:** Mọi bản sao/chỉnh sửa mã nguồn (kể cả khi nhờ AI đọc rồi viết lại) phải giữ giấy phép **GPL-3.0-or-later** và ghi rõ nguồn. Nếu áp dụng cách làm/ý tưởng của Ngó Sen sang bộ gõ khác, vui lòng ghi nguồn kèm liên kết tới repo này.

<a id="english"></a>

## English

SenMint is a Vietnamese input method for Linux (`fcitx5`), licensed under **GPL-3.0-or-later**. This repository (`minhmoi07/ngosen-personal-mint`) is a personal frozen fork detached from upstream `ngosen/ngosen`.

It features two typing modes—**Gõ Sen** (direct typing without preedit) and **Preedit**—powered by the Rust [bamboo-core](https://github.com/bamboo-vi/bamboo-core) (MIT) by [@nguyen10t2](https://github.com/nguyen10t2), ported from Go [bamboo-core](https://github.com/BambooEngine/bamboo-core) by [@t1ld3x](https://github.com/t1ld3x). The English dictionary comes from [SCOWL](https://wordlist.aspell.net), and the diacritic prediction counts are generated by [Tim Sen](https://github.com/ngosen/timsen) (CC BY-SA 4.0).

If you reuse Ngó Sen's code, keep the GPL license and notices (including when rewritten by AI). If you port its approaches to another input method, credit this repository with a link. The full documentation above is in Vietnamese.
