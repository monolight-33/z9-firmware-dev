Z9 C5.32 FINAL41 (2026-12-28) — Open Gate 3:2 修复 + HN35 缓冲满续拍（实验候选）

用途：尼康 Z9 官方 C5.32 底座上的功能补丁固件；刷机文件名必须是 Z_9_0532.bin。

== 产物 ==
主固件：Z_9_0532.bin（本目录根下）
  container SHA-256 : 57146c19af4d4d7a60ec7bb2ebbcad85a5e7dcfbf78a8932b0a08e2013bce5d5
  eg payload SHA-256: d48a64eb6d0eeb7e07e3ff386629ae8adfda5dbfb0a05a02f75016aff6e683fd
  header SHA-1      : 64465236d1bbafbad36abe64e798f46ff664a2f3
  size              : 101,846,611 B

备份/回退：
  fallback/Z_9_0532_FINAL40_OGTEST.bin = FINAL40（仅 Open Gate 3:2 修复，无 HN35）
    container SHA-256: 9598a1830ff14d1bc65b02946e9fb0f7203c98ef3ce7fe68f0b7ca91bf5b27f6
  fallback/Z_9_0532_FINAL35_STABLE.bin = FINAL35（GitHub v2.1.0 稳定线）
    container SHA-256: d4db760c7bb625fadbe06952b614380f720d4049b3b57b96ce0309d9f1a275d3
  experimental/Z_9_0532_FINAL42_HN48.bin = FINAL41 + HN48 门控 60/s 检测（更高风险，仅测试）
    container SHA-256: 2aded8ae7c3ebd9695911349ccacf67f28ab2732457f9b0a651a3b2a6b36fe2d

== 相对 FINAL35 的改动 ==
1. Open Gate N-RAW 3:2 菜单保持修复（继承 FINAL40_OGTEST）：
   - params 行 80-82（8.3K 3:2 30/25/24p）的 format 字段 7→6（N-RAW 的 format 是 6），size 字段 6→7；
   - 两处摘要扫描参数表基址改到 cave 0x40AF3500，循环上限 80→83 条；
   - 解决选中 [FX] 8256×5504 30p 后退出重进跳回 8256×4644 30p 的问题。
2. HN35 缓冲满续拍（Born2Ski v16「Continue when buffer full」的 Z9 静态移植，5 个 patch）：
   - cave eg+0x898600 (VA 0x409F8600) 384 B；
   - 4 个 hook：0x40F84218 (K)、0x40F8437C (F2)、0x40F84278 / 0x40F8428C (Q1/Q2)；
   - 只在 C15(6)/C30(3) 且画质为 RAW(1)/RAW+JPEG(0) 时 keep_going；JPEG-only 与其它模式保持原厂；
   - Z9 flag ID 与 Z8 差 -2：0x53/0x54；卡满仍由原厂 FREE_FRAMES 停止。

== 保留的既有功能 ==
FINAL35 的 H.265 五档、ProRes 422 LT/Proxy 菜单行与当前行高亮、Log 三档（N-Log/S-Log3/Log3G10，重启需重选）、
五类 AF 优化模型、C15/C30 RAW 预拍（v3 底座）、Open Gate 3:2 菜单行、4.1K 3:2 等；ProRes 422 HQ 仍为原厂。

== 离线验证 ==
- dev/tools/gate.py：PASS（fail 0，warn 1：工具环境缺 port/STRING_IDS.md 参考表，不影响构建与校验）
- dev/tools/verify_image.py：容器 CRC、模块名、header SHA-1、3×Ver.05.32.00 全部通过
- qemu（FINAL41）：启动/菜单正常；VFT 选 ProRes 422 LT → format=4、grade=3，重开停在 LT；
  N-RAW 下选 [FX] 8256×5504 30p → nsize=7、nfps=4，退出重开 Frame size 页黄条停在 8256×5504 30p（/root/qmenu/runs/f41-og，44 步 ok）。
- qemu（FINAL42）：启动并进入 PHOTO SHOOTING MENU（/root/qmenu/runs/f42-boot2，4 步 ok）；未做更深入功能回归。
- HN35 / HN48 的实际续拍与检测行为在 qemu 里无法触发（qemu 不能进入 C15/C30 连拍或真实主体检测），只能静态/Unicorn 验证逻辑（HN48 门控逻辑沿用 FINAL38 的 Unicorn PASS）。

== 真机待验证（首次上机建议） ==
1. 先备份官方 Z9 C5.32 固件（文件名 Z_9_0532.bin，SHA-256 2f13e75d38cd5b65da5b1f21a7828bc8a65ab17dc4c1b435b040ee62d2ed1d81）。
2. 刷入本包 Z_9_0532.bin；开机确认能正常进入菜单。
3. Frame size/frame rate → N-RAW 3:2：选 [FX] 8256×5504 30p，退出再进确认保持；录一段 N-RAW 确认文件真实为 3:2 8256×5504，并确认 8.3K 16:9 30p 仍可选。
4. C15/C30 + RAW（或 RAW+JPEG）拍 1-2 秒：缓冲满后是否继续拍、松快门是否停、NEF 是否完整、卡满是否仍停。
5. 如遇异常（卡死/死机/文件损坏/连拍异常），立即断电并刷回 fallback/FINAL40_OGTEST 或 FINAL35，或官方 C5.32。

== 已知风险与未包含 ==
- HN35 改动会影响连拍/缓冲/写卡路径，真机未验证；FINAL41 属实验候选，不建议在重要拍摄使用。
- FINAL42 额外包含 HN48 Detection 60/s 门控（影响 AF 检测与发热/稳定性），风险更高，仅用于测试。
- Open Gate 3:2 修复目前只在 qemu 验证，真机录制的实际文件尺寸/回放仍待验证。
- ProRes 422 LT/Proxy 目前只是菜单/封装标签，真机码率仍约 910 Mbps（编码核心仍是原厂 HQ），Z9 原厂没有 Z8 式编码器档位入口。
- Log 三档只改变成像曲线/色域矩阵，MOV 元数据仍为 bt709，无 NCDT / View Assist / 回放标签；Log 选择不持久化，重启需重选（持久化实现会导致 VFT 冻结，已停用）。
- 预拍摄只实现 HE / HE★；Z9 没有“不压缩 RAW”，选“无损压缩”也按 HE★ 编码。
- Z8 的 3D LUT 监看/回放没有进入本包：它依赖 Fenestra 运行时、lut.wlm 插件与 Z8 的 UI/图像管线钩子，Z9 底座不含这套运行时；LUT 页面视口修复是 Z8 专属，不能直接用于 Z9。
- 不包含：Z8 的 Live Photo、颗粒/HDF、卡内 WAV、Bird Radar、VIP 人脸优先、S&Q、HN48 以外的 Z8-EX 项。

== 回退 ==
1. fallback/Z_9_0532_FINAL40_OGTEST.bin（仅 Open Gate 修复，无 HN35）
2. fallback/Z_9_0532_FINAL35_STABLE.bin（稳定线，GitHub v2.1.0）
3. 官方 Z9 C5.32（2f13e75d...）
刷机文件名统一为 Z_9_0532.bin；不要中途断电；不要同时放置多个 Z_9_0532.bin。

仓库/源码：https://github.com/monolight-33/z9-firmware-toolkit （稳定发布仍为 v2.1.0 FINAL35；本包为本地实验包，未作为稳定版推送）