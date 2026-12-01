# Yomi-Game-Mod-FPS

Danh mục FPS cho Yomi-Game Mod Launcher / FPS backend catalog for Yomi-Game Mod Launcher.

## Nội dung / Contents

- [Giới thiệu / About](#giới-thiệu--about)
- [Bắt đầu / Getting started](#bắt-đầu--getting-started)
- [Sử dụng / Usage](#sử-dụng--usage)
- [Kiểm thử / Tests](#kiểm-thử--tests)
- [Phát hành / Deployment](#phát-hành--deployment)
- [Tác giả / Authors](#tác-giả--authors)
- [Ghi nhận / Acknowledgements](#ghi-nhận--acknowledgements)

## Giới thiệu / About

`fps.json` describes the existing native, .NET and registry approaches. It does not contain executables or add support by itself. Using FPS tools can violate game terms; the user assumes the risk.

## Bắt đầu / Getting started

Read [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md), then inspect `fps.json`. The launcher integration for 0.0.9 is still being developed.

## Sử dụng / Usage

The Genshin extension uses `fpsUnlock: true`; HSR and HI3 use their game IDs. Other games do not become supported merely by editing the catalog.

## Kiểm thử / Tests

Validate JSON syntax and compare entries against the supported launcher backends and upstream release metadata.

## Phát hành / Deployment

Publish `fps.json` on the default branch. The launcher must validate untrusted catalog data and retain its built-in fallback.

## Tác giả / Authors

Yomi-Project; FPS backends and source projects by [xiaonian233](https://github.com/xiaonian233/genshin-fps-unlock), [34736384](https://github.com/34736384/genshin-fps-unlock), [SpectrumQT](https://github.com/SpectrumQT/GI-FPS-Unlocker-Package), and [TwintailTeam](https://github.com/TwintailTeam/KeqingUnlock). See each upstream repository for its license.

## Ghi nhận / Acknowledgements

[Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) · [Yomi-Project website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [License](LICENSE).
