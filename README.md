# Yomi-Game-Mod-FPS

Danh mục FPS cho Yomi-Game Mod Launcher / FPS backend catalog for Yomi-Game Mod Launcher.

## Nội dung / Contents

- [Giới thiệu / About](#giới-thiệu--about)
- [Bắt đầu / Getting started](#bắt-đầu--getting-started)
- [Sử dụng / Usage](#sử-dụng--usage)
- [Kiểm thử / Tests](#kiểm-thử--tests)
- [Phát hành / Deployment](#phát-hành--deployment)
- [Xây dựng bằng / Built Using](#xây-dựng-bằng--built-using)
- [Tác giả / Authors](#tác-giả--authors)
- [Ghi nhận / Acknowledgements](#ghi-nhận--acknowledgements)

## Giới thiệu / About

`fps.json` là danh mục FPS mà Yomi-Game Mod Launcher đọc lúc khởi động (cache `Data\Extensions\fps.cache`, có bản dự phòng biên dịch sẵn).

- `unlockers[]`: 3 bộ mở khoá **tích hợp sẵn trong app** — Genshin native (`unlockfps.exe` đi kèm bản cài, nguồn `xiaonian233/genshin-fps-unlock` 7.2), gói .NET của SpectrumQT (`SpectrumQT/GI-FPS-Unlocker-Package`, bản gốc `34736384/genshin-fps-unlock` — từ **v3.6.0** bổ sung HDR registry persistence & đa ngôn ngữ), Registry cho HSR/HI3 (KeqingUnlock, có sao lưu).
- `games{}` (0.1.0): trạng thái của **đủ 14 game** — `unlocker` (có bộ mở khoá), `ingame` (dùng tuỳ chọn trong game), `unsupported` (Endfield: công cụ hiện có phải tiêm vào tiến trình có anti-cheat ACE).
- `excluded[]`: công cụ bị loại và lý do.

Repo không chứa tệp thực thi. Dùng công cụ FPS có thể vi phạm điều khoản game; người dùng tự chịu rủi ro.

`fps.json` is the FPS catalog the launcher reads at startup: 3 built-in unlockers, a status for all 14 games (`games{}`, 0.1.0) and the excluded tools.

## Bắt đầu / Getting started

Đọc [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md). Trong app: **Cài đặt → FPS Unlocker** hiển thị danh mục (nguồn trực tuyến / cache / tích hợp) và trạng thái từng game. Launcher ≥ 0.0.9 đọc `unlockers[]`; ≥ 0.1.0 đọc thêm `games{}`.

## Sử dụng / Usage

Extension Genshin khai báo `fpsUnlock: true`; HSR/HI3 dùng mã game. Thêm game mới vào `games{}` chỉ đổi phần hiển thị trạng thái; muốn có bộ mở khoá thật phải có backend trong app (native/registry/dotnet) và mục trong `unlockers[]`.

## Kiểm thử / Tests

Validate JSON syntax and compare entries against the supported launcher backends and upstream release metadata.

## Phát hành / Deployment

Publish `fps.json` on the default branch. The launcher must validate untrusted catalog data and retain its built-in fallback.

## Xây dựng bằng / Built Using

- JSON catalog (`fps.json`, schema 1)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native (`src/catalogs.cpp`, `src/fps.cpp` on Windows), Kotlin / Jetpack Compose (Android)

## Tác giả / Authors

Yomi-Project; FPS backends and source projects by [xiaonian233](https://github.com/xiaonian233/genshin-fps-unlock), [34736384](https://github.com/34736384/genshin-fps-unlock) (v3.6.0: HDR registry persistence), [SpectrumQT](https://github.com/SpectrumQT/GI-FPS-Unlocker-Package), and [TwintailTeam](https://github.com/TwintailTeam/KeqingUnlock). See [CREDITS.md](CREDITS.md) and each upstream repository for its license.

## Ghi nhận / Acknowledgements

[Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) · [Yomi-Project website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [License](LICENSE).
