<img src="images/icon.png" width="96" align="right" alt="ChipCheck">

# ChipCheck

Check your PC's health with a deck of cards. For Windows 10/11 x64, as an installer or a portable `.exe`.

**[Download the latest version](../../releases/latest)**

- `ChipCheck-Setup-…exe`: installer with Start menu shortcut and uninstaller
- `…-portable.zip`: unzip it and open `ChipCheck.exe`, nothing to install

The file is not digitally signed yet, so Windows SmartScreen may warn about an unknown publisher.

![Dashboard](images/dashboard.png)

## What it does

- **CPU, RAM, GPU and VRAM tests** that verify every result, so a calculation error is caught, not hidden
- **3D test** with four card-game scenes, compared pixel by pixel to find artifacts
- **Drive health** (S.M.A.R.T.) and a quick speed test
- **Benchmarks**: CPU, GPU, RAM, and one PC SCORE for the whole computer
- **Stability test**: every part in turn, then everything together
- **Report** as HTML and JSON

Values that cannot be read are shown as N/A. ChipCheck never makes up a number.

![House of Cards](images/house_of_cards.png)
![Swirl Tunnel](images/swirl_tunnel.png)

## Good to know

- Stress tests make the PC hot and loud. Save your work first.
- The app asks for Administrator rights to read the health of SATA drives.
- CPU temperature is not shown yet.
- Tested so far on one PC only: Windows 10, AMD Ryzen and AMD Radeon. NVIDIA, Intel and Windows 11 are untested.
- Exported reports contain the PC name and drive serial numbers. Check them before you share one.
- The CPU score is an estimate on the Cinebench R23 scale, not an official Cinebench result. ChipCheck is not connected with Maxon.

## Tiếng Việt

ChipCheck kiểm tra sức khỏe máy tính: ép tải và dò lỗi CPU, RAM, GPU, VRAM, xem tình trạng ổ cứng, chấm điểm và thử độ ổn định. Tải ở mục [Releases](../../releases/latest): chọn `ChipCheck-Setup` để cài đặt, hoặc bản `portable.zip` để giải nén và chạy ngay.

## Licence

Free to use. All rights reserved, see [LICENSE.txt](LICENSE.txt). The source code is not public.
