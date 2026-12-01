# Hướng dẫn tích hợp FPS / FPS integration guide

## Tiếng Việt

`fps.json` là danh mục dữ liệu schema 1, không phải mã thực thi. `unlockers` chứa `id`, `games`, `name`, `author`, `repo`, `asset`, `method`, `license` và `note`; `asset: null` nghĩa là không tải tệp. Trường `asset` của gói SpectrumQT là **chuỗi nhận diện**, không phải tên tệp cố định. Chỉ tải từ nguồn gốc khi backend đã hỗ trợ và xác minh kết quả.

Manifest extension hiện có thể khai báo `"fpsUnlock": true` cho Genshin (`gi`). Không tự ý đặt cờ này cho game khác: HSR và HI3 được nhận diện theo `id` và dùng cài đặt registry riêng. Danh mục chỉ mô tả backend; không tự làm extension mới hỗ trợ FPS.

```json
{"id":"gi","fpsUnlock":true}
```

Launcher 0.0.8 chưa đọc danh mục này; tích hợp 0.0.9 phụ thuộc lõi đang phát triển. Giữ fallback, không chạy mã từ JSON; cảnh báo điều khoản game. EightySixK/Arknights-Endfield-FPS-Unlocker bị loại vì `ace_inject`.

## English

`fps.json` is schema-1 data, not executable code. Each `unlockers` entry contains `id`, `games`, `name`, `author`, `repo`, `asset`, `method`, `license` and `note`. A null `asset` means no download. The SpectrumQT asset string is a **match substring**, not a fixed filename; download from upstream only when a supported backend can validate and use it.

Existing extension manifests may set `"fpsUnlock": true` for Genshin (`gi`), as above. HSR and HI3 are recognized by game ID and use the separate registry settings backend; setting this flag for arbitrary games does not add support. The catalog describes backends, not executable extensions.

Launcher 0.0.8 does not read this catalog; 0.0.9 integration is in development. Preserve the built-in fallback, never execute JSON as code, and warn about game terms. EightySixK/Arknights-Endfield-FPS-Unlocker is excluded because of `ace_inject`.
