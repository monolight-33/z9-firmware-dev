# Z9 固件开发版（开发过程与阶段成果）

本仓库保存 Nikon Z9 C5.32 固件移植的开发过程、源码、工具链、阶段成果和验证记录。
打包工具与发布包在另一个仓库：[monolight-33/z9-firmware-toolkit](https://github.com/monolight-33/z9-firmware-toolkit)。

## 内容

- `DEVELOPMENT.md` / `TOOLCHAIN.md` / `HANDOFF.md`：开发流程、工具链与交接说明
- `dev/`：源码与生成器、feature JSON、构建与校验工具、地址/符号映射、qmenu harness
- `docs/`：进度表、交付说明、真机死机/冻结记录
- `custom-builder/`：功能自选打包工具的 qmenu 验证结果与截图（工具本身在主仓库 `custom-builder/`）
- `stages/FINAL41_2026-12-28/`：FINAL41（Open Gate 3:2 修复 + HN35 续拍）/ FINAL42（+ HN48 门控）阶段说明与 feature JSON

## Releases

- `dev-handoff-2026-12-24`：源码交接包（不含官方固件）与 qmenu 证据包

## 真机验证状态

- 最后真机反馈停在 FINAL34：Video file type 页不卡，但选 ProRes 422 LT 后高亮仍回 HQ。
- FINAL35 真机确认：VFT 不卡；H.265 10-bit + Log 三档可录；60%/20% 码率 225.41/77.70 Mbps；ProRes LT/Proxy 仅封装标签（码率仍约 910 Mbps），Open Gate 3:2 菜单行未生效。
- FINAL40_OGTEST / FINAL41 / FINAL42 仅离线 qemu 验证，尚未真机验证；HN35/HN48 为实验项。

## 声明

- 本仓库不包含官方固件二进制，请勿分发官方固件；官方固件版权归尼康所有。
- 本项目为非官方社区项目，与尼康无关；刷机风险自担，请保留官方 C5.32 与 FINAL35 回退。
- Log 写回（持久化）会导致无法回放视频，相关实现已停用；H.265 压缩比 100%/60%/45%/30%/20%（8K30 10-bit 真机 60%≈225.41 Mbps、20%≈77.70 Mbps）。
