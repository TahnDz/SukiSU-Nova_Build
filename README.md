# SukiSU Nova — Auto Build & Release

[![Build & Release](https://github.com/TahnDz/SukiSU-Nova_Build/actions/workflows/build-release.yml/badge.svg)](https://github.com/TahnDz/SukiSU-Nova_Build/actions/workflows/build-release.yml)

Repo này **tự động theo dõi upstream [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)** và tự build + phát hành bản release đầy đủ mỗi khi upstream có commit mới. Không cần cài đặt gì trên máy cá nhân — mọi thứ chạy trên GitHub Actions.

---

## 🇻🇳 Tiếng Việt

### Cách hoạt động

1. **`track-upstream`** chạy định kỳ 30 phút/lần (cron của GitHub Actions, chạy trên server GitHub — máy bạn tắt vẫn hoạt động).
2. Workflow so sánh commit mới nhất của upstream với commit đang lưu trong `.upstream-ref`.
3. Nếu upstream có commit mới:
   - Toàn bộ source upstream được sync vào repo (giữ nguyên `.github/` của repo này),
   - `versionCode` được tính lại theo công thức upstream (`30000 + số commit + 996`),
   - Repo được push → tự động kích hoạt **`build-release`**.
4. **`build-release`** build toàn bộ pipeline rồi tạo GitHub Release với tag `auto-<7 ký tự sha>`.

### Nội dung release

| Thành phần | Chi tiết |
| --- | --- |
| Manager APK | `SukiSU_Nova_<phiên bản>_<versionCode>-<sha>-release.apk` — kèm randomizer identity như bản release chính thức (ẩn fingerprint `libksud.so`, class, service…) |
| Kernel module (LKM) | 9 biến thể KMI: `android12-5.10` → `android17-6.18-kg5/kg6`, build bằng image DDK `ddk-min` |
| ksud | 4 kiến trúc: `aarch64` / `arm` / `x86_64` / `riscv64` (riscv64 build bằng nightly + `-Z build-std`) |
| Embedded payloads | `ksuinit` + BuiltZygisk được nhúng sẵn vào ksud trước khi build |

### Lệnh thủ công

- **Build lại ngay**: tab *Actions* → *Build & Release* → *Run workflow*.
- **Dọn release cũ**: chọn *Run workflow* với input `delete_previous = true` (xóa mọi release `auto-*` trước khi phát hành).
- **Sync thủ công**: tab *Actions* → *Track Upstream* → *Run workflow*.

### Ký (sign) APK bằng key riêng (tuỳ chọn)

Mặc định APK được ký bằng keystore tự sinh. Muốn dùng key của bạn, thêm repository secrets:

| Secret | Ý nghĩa |
| --- | --- |
| `KEYSTORE_FILE` | Keystore định dạng base64 |
| `KEYSTORE_PASSWORD` | Mật khẩu keystore |
| `KEY_ALIAS` | Alias của key |
| `KEY_PASSWORD` | Mật khẩu key |

### Ghi chú

- Nếu `BuiltZygisk` hoặc `riscv64` build lỗi, pipeline vẫn tiếp tục — release sẽ thiếu payload đó nhưng không bị chặn.
- `versionCode` luôn khớp với upstream vì source build checkout trực tiếp từ upstream tree tại commit đã track.

---

## 🇬🇧 English

This repo **automatically tracks upstream [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)** and builds + publishes a full release whenever upstream lands a new commit. Nothing runs on your machine — everything happens on GitHub Actions.

### How it works

1. **`track-upstream`** runs every 30 minutes (GitHub Actions cron — server-side, works while your machine is off).
2. The workflow compares the upstream `main` HEAD with the SHA stored in `.upstream-ref`.
3. When upstream moved:
   - the whole upstream tree is synced into this repo (this repo's own `.github/` is preserved),
   - `versionCode` is recomputed with the upstream formula (`30000 + commit count + 996`),
   - the repo is pushed, which automatically triggers **`build-release`**.
4. **`build-release`** runs the full pipeline and publishes a GitHub Release tagged `auto-<short sha>`.

### Release contents

| Component | Details |
| --- | --- |
| Manager APK | `SukiSU_Nova_<version>_<versionCode>-<sha>-release.apk` — includes the upstream release-identity randomizer (obfuscated `libksud.so`, classes, services…) |
| Kernel modules (LKM) | 9 KMI variants: `android12-5.10` → `android17-6.18-kg5/kg6`, built with the `ddk-min` DDK images |
| ksud | 4 architectures: `aarch64` / `arm` / `x86_64` / `riscv64` (riscv64 via nightly + `-Z build-std`) |
| Embedded payloads | `ksuinit` + BuiltZygisk are embedded into ksud before packaging |

### Manual triggers

- **Rebuild now**: *Actions* → *Build & Release* → *Run workflow*.
- **Clean old releases**: run the workflow with input `delete_previous = true` (removes all `auto-*` releases first).
- **Force a sync**: *Actions* → *Track Upstream* → *Run workflow*.

### Signing with your own key (optional)

By default the APK is signed with an auto-generated keystore. To use your own, add repository secrets:

| Secret | Meaning |
| --- | --- |
| `KEYSTORE_FILE` | Keystore, base64 encoded |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |

### Notes

- If `BuiltZygisk` or the `riscv64` target fails, the pipeline continues — the release ships without that payload instead of being blocked.
- `versionCode` always matches upstream because the build checks out the upstream tree at the exact tracked commit.

---

## 🇨🇳 中文

本仓库**自动跟踪上游 [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)**,每当上游有新提交时,自动构建并发布完整 Release。一切都在 GitHub Actions 上运行,无需本地环境。

### 工作原理

1. **`track-upstream`** 每 30 分钟运行一次(GitHub Actions 的 cron,在 GitHub 服务器上执行,本机关机也照常运行)。
2. 工作流对比上游 `main` 的最新提交与 `.upstream-ref` 中保存的 SHA。
3. 若上游有更新:
   - 将上游整个源码树同步到本仓库(保留本仓库自己的 `.github/`),
   - 按上游公式重新计算 `versionCode`(`30000 + 提交数 + 996`),
   - 推送仓库,自动触发 **`build-release`**。
4. **`build-release`** 运行完整流水线,并发布 tag 为 `auto-<短SHA>` 的 GitHub Release。

### Release 内容

| 组件 | 说明 |
| --- | --- |
| Manager APK | `SukiSU_Nova_<版本>_<versionCode>-<sha>-release.apk`,包含与官方发布一致的标识随机化(混淆 `libksud.so`、类名、服务名等) |
| 内核模块 (LKM) | 9 个 KMI 变体:`android12-5.10` → `android17-6.18-kg5/kg6`,使用 `ddk-min` DDK 镜像构建 |
| ksud | 4 种架构:`aarch64` / `arm` / `x86_64` / `riscv64`(riscv64 使用 nightly + `-Z build-std`) |
| 内嵌载荷 | 打包前将 `ksuinit` 与 BuiltZygisk 嵌入 ksud |

### 手动操作

- **立即重新构建**:*Actions* → *Build & Release* → *Run workflow*。
- **清理旧 Release**:运行工作流时将输入 `delete_previous` 设为 `true`(先删除所有 `auto-*` Release)。
- **手动同步**:*Actions* → *Track Upstream* → *Run workflow*。

### 使用自己的签名密钥(可选)

默认使用自动生成的 keystore 签名 APK。如需使用自己的密钥,请添加仓库 Secrets:

| Secret | 含义 |
| --- | --- |
| `KEYSTORE_FILE` | Keystore(base64 编码) |
| `KEYSTORE_PASSWORD` | Keystore 密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |

### 说明

- 若 `BuiltZygisk` 或 `riscv64` 构建失败,流水线会继续 — Release 只是缺少该载荷,不会被阻断。
- `versionCode` 始终与上游一致,因为构建直接在跟踪的上游提交上检出源码树。

---

## License

Build scripts in this repository follow the licensing of [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) (GPL-3.0). SukiSU Nova upstream: [LICENSE](https://github.com/SukiSU-Nova/SukiSU-Nova/blob/main/LICENSE).
