# gameboymini 代码 Review（2026-12-22）

> 范围：retro-go 嵌套仓 16 个本地提交（vs 上游 4ced120），19 文件 +2510/-204；
> 外仓 3 提交；ESP32-S3-Touch-LCD-1.54 厂商仓 1 提交（仅 .gitignore，忽略）。
> 项目已从 ~/.Trash/gameboymini-20261213 移回 ~/esp32/gameboymini（mv，单一真源）。

## 结论速览

| 级别 | 数量 | 一句话 |
|------|------|--------|
| P0 | 1 | 15 个中文本地化+移植提交只存在这一块盘上，origin 指向上游推不了 |
| P1 | 3 | 语言菜单双 "English"；OPTION 长按关机是死代码；PWR 键唤不醒睡眠 |
| P2 | 4 | 电池公式双源+日志刷屏；CJK 字体无再生工具；ES8311 采样率切换不重配；sdkconfig 自相矛盾 |
| P3 | 4 | 卫生类小项 |

---

## P0 — 成果只有一份本地副本

**现状**：`retro-go/` 的 origin = `https://github.com/ducalex/retro-go.git`（上游），本地 ahead 15
（板级移植 + ES8311 音频修复 + 按键重映射 + 电池 + 中文本地化/字模）。这 15 个提交推不到上游，
GitHub 上的 andjiang0083/gameboymini 只有外仓（gitlink 指向上游没有的 commit = 悬空引用）。
唯一备份 `_trash-bundles/gameboymini-retro-go-cjk-20261213.bundle`(61K) 也在同一块盘。

**建议**：GitHub 建 fork（如 andjiang0083/retro-go-gameboymini-s3），把本地 remote 改指 fork 后推送；
外仓 .gitmodules/gitlink 补齐或改为普通目录收编。touch-lcd 那 1 个提交（.DS_Store ignore）价值低，可弃。

**验证**：`git ls-remote <fork> | grep <commit-sha>` 能在远端查到 cde346f 等即算数。

---

## P1 — 功能 bug

### 1. 语言菜单显示两个 "English"
`components/retro-go/translations.h:5` — `[RG_LANG_ZH] = "English"`（FR 改 ZH 时的复制粘贴残留）。
语言菜单实际显示 English / English / Deutsch，第二项才是中文。
**修**：改成 `"中文"`（或 `"简体中文"`，注意字模覆盖——「中文」二字需确认在 ArialCJK12 的 358 字内，
「简」不在当前子集里的话用「中文」）。**验证**：真机进语言菜单看三项标签。

### 2. OPTION 长按 3s 关机 = 死代码
`launcher/main/main.c` retro_loop：长按计时块之后紧跟
`if (joystick & (MENU|OPTION)) rg_gui_options_menu();` —— 模态菜单在同一次按键当轮就打开并阻塞主循环，
3s 计时器永远没机会触发；取消菜单后若键仍按住会反复弹菜单。
**修**（二选一）：a) 菜单改为「按键释放且按住 <3s」才打开（释放沿判断）；b) 删掉长按关机——
About/Options 菜单里已有 Shutdown 项（rg_gui.c case 5 + launcher shutdown_cb），功能不缺失。
**验证**：真机按住 RIGHT 3s——当前预期是弹菜单而非关机。

### 3. PWR 键唤不醒睡眠
同文件 sleep 分支：背光压最低后 `rg_input_wait_for_key(RG_KEY_ANY, ...)` 等待唤醒，
但 GPIO5(PWR) 不在 RG_GAMEPAD_GPIO_MAP（只有 GPIO0/GPIO4），gamepad_state 永远不含 PWR 位
→ 只能靠触摸或 LEFT/RIGHT 唤醒；用户按 PWR 睡再按 PWR 醒 = 无反应。
（前面那个 2s「等待释放」也是空转：PWR 未映射，第一次调用立即返回。）
**修**：唤醒循环改为直接轮询 `gpio_get_level(GPIO_NUM_5)==0 || rg_input_key_is_pressed(RG_KEY_ANY)`。
**连带**：唤醒的那次触摸会 latch 成第一个按键（幻影按键，可能直接弹菜单）——唤醒后丢弃首个触摸事件。
**验证**：真机 PWR 睡→PWR 醒；触摸醒→不触发按键。

---

## P2 — 稳健性 / 可维护性

### 4. 电池：公式双源 + 日志刷屏
`rg_input.c` rg_input_read_battery_raw 里 inline 算了一份 `(v-3.5)/0.7*100`（仅用于日志），
真正 .level 用 config.h 的 RG_BATTERY_CALC_PERCENT 宏——两份同构公式，改校准必漂移。
且 system_monitor_task 每 2s 调一次 → RG_LOGI 每 2s 一条，充电时再+一条。
**修**：日志直接用宏结果（或降为 RG_LOGD/删除），单一真源。

### 5. CJK 字模是孤儿生成物
ArialCJK12.c（358 字模/7202B）由 gen_* 脚本生成，脚本已在 cde346f 删除。
已实测：translations.h 全部 263 个 CJK 字符 100% 覆盖（当前无缺字）。
但今后任何新中文串超集 → 静默丢字（空白glyph），且无法再生成。
**修**：重建最小生成脚本 + 加机器门禁脚本：提取 translations.h CJK 集合 ∖ 字模表集合，非空即 FAIL
（可挂 pre-commit / 构建前检查，符合「机器可判的不用人判」）。

### 6. ES8311 三个隐患
`drivers/audio/es8311.h`：
- es8311_codec_init() 只在 driver_init 调用；driver_set_sample_rates 切采样率时不重配 codec
  （REG02-08 分频留默认值）。**真机验证项**：48kHz 游戏后玩 44.1kHz 游戏，听音高/是否静音；
  有问题则在 set_sample_rate 里按新 fs 重算时钟寄存器。
- FD/FE/FF chip-ID 寄存器定义了却从未读——init 时读一次并打日志（对齐 cst816s 的做法），排障省力。
- 音量硬编码 75%（REG32=191），系统音量菜单不作用到 codec；可把音量映射到 REG32。
- 代码注释自己留了「if audio is silent, change 0xBF」——说明 REG01=0x3F 的 MCLK 来源当时没完全确定，
  建议真机多机种过一遍音频后把注释改成结论。

### 7. sdkconfig 自相矛盾
`targets/esp32-s3-touch-lcd-1.54/sdkconfig`：line 11 `FLASHMODE="dio"` vs line 24 `FLASHMODE_QIO=y`
（Kconfig choice 以 QIO 生效，dio 是手工残留；板子确实是 QIO flash）。
另有 `SPIRAM_IGNORE_NOTFOUND=y`（掩盖 PSRAM 探测失败，板子必有 PSRAM，风险低）。
**修**：只保留真正改动的少数项成 sdkconfig.defaults，其余删掉让 IDF 重新生成，消除手工漂移。

---

## P3 — 卫生 / 顺手项

8. `.hermes/task1-es8311-init.md` 被 track（后来才加的 ignore，文件已在库里）→ `git rm --cached`。
9. cst816s.h 死代码：cst816s_touched / touch_x / touch_y 只写不读；ZONE_SIZE=80 硬编码，
   可用 RG_SCREEN_WIDTH/3 推导。九宫格本身无去抖——80px 大区抖动概率低，可接受。
10. 外仓 track 了 3 个 .img（~14MB）：现阶段可接受；固件再多就挪 Release/LFS，别进 git 历史。
11. 字体菜单会自动把 ZH 用户锁到 Arial CJK、切回英文锁回默认字体——会覆盖用户手选的字体偏好，
    属有意设计但值得在文档里写一句。
12. 厂商目录 655MB（examples/Arduino 库）：按「第三方源码安全」原则不动，仅记录体积来源。

## 查过没问题的（避免重复怀疑）

- rg_i2c_init() 有 i2c_initialized 幂等保护，cst816s_init 与 es8311_codec_init 重复调用安全。
- 上游 i2s.c 已处理 RG_GPIO_SND_AMP_ENABLE(GPIO7) 的 mute/enable 时序，本地无需重复。
- translations.h 无法语残留、UTF-8 编码正常；ZH 表 192 条串齐全。
- rg_system.c 低电 1% 自动关机 + shutdown_cleanup 里 RG_CUSTOM_PLATFORM_DEINIT（GPIO2 拉低断电）
  顺序正确，#ifdef 保护不影响其他 target。
- 九宫格边界：x/y clamp 到 239 后 row/col ≤2，zone_map 不会越界。
- 外仓/内仓 git status 均干净；三仓提交历史完整。

## 建议执行顺序

1. P0 建 fork 推送（先保命）→ 2. P1-1 一行修「中文」标签 → 3. P1-2/3 按键逻辑（同一文件一起改，
真机一轮验证三项）→ 4. P2-4/5 电池+字模门禁 → 5. P2-6 ES8311 真机验证 → 6. P3 顺手清。

---

## 修复记录（2026-12-22 深夜，全部完成，待真机验证）

**范围约束**：仅 `~/esp32/gameboymini` 树（target=esp32-s3-touch-lcd-1.54，240×240 方屏+九宫格）；
tab5/claw4 等其他硬件树零改动（find 验证无新文件）。launcher/rg_input/translations 为仓内共享代码，
但本仓只为这一块板构建。

| 项 | 修复 | 提交 |
|----|------|------|
| P0 | 嵌套仓实为 shallow clone（depth-1@4ced120，push 被拒的根因）→ `fetch --unshallow` 补全 2176 提交 → 推送 **andjiang0083/retro-go-gameboymini-s3**（master=5a769ff）+ 重建 **andjiang0083/gameboymini**（main=8e2d06d）；外仓 gitlink 已可在 fork 解析 | 两仓 |
| P1-1 | ZH 标签改 **"Chinese"**（exonym）而非「中文」：语言菜单在 EN/DE 下浏览时当前是拉丁字体，「中文」二字无字模会渲染空白；exonym 任何字体可渲染 | 0bb8f36 |
| P1-2 | OPTION 改**按下沿**计时 + **释放沿**开菜单；按住穿过模态菜单不会误触 3s 关机 | 7e8d97f |
| P1-3 | 睡眠唤醒改 GPIO5 直接轮询（释放等待→唤醒等待→幻影事件排空）；PWR 不在键映射所以 wait_for_key 永远等不到 | 7e8d97f |
| P2-4 | 电池内联重复公式+每 2s 日志删除，宏为单一真源 | 517b775 |
| P2-5 | 字模补 5 个缺字（。，！？：——被 ~15 条中文串使用但渲染空白）：358→363 字模，旧字模字节不变（+52B）；恢复 gen_arial_font.py（修字符收集盲区）+ 新增 check_font_coverage.py 门禁。**门禁双向验证**：旧字体 FAIL 恰好列出 5 字 / 新字体 PASS 268/268；点阵往返解码形状目视确认（。圆圈/！竖点/？钩点） | fc056b4 |
| P2-6 | ES8311 init 读 FD/FE/FF chip-ID（死总线打 WARN 不再假成功）；REG02-08 采样率分频留默认——**标注真机验证项，未盲改** | 7fca13c |
| P2-7 | ~~sdkconfig FLASHMODE "dio"→"qio"~~ **回退**：构建后发现 app 级 sdkconfig（launcher/sdkconfig，6月17日旧文件）优先于 SDKCONFIG_DEFAULTS，增量构建根本不用 target 文件；生效值=字符串 "dio" 覆盖 QIO choice（bootloader 按字符串配 SPI）→ 新 img 与已验证 v1.0.3 同为 DIO，刷机安全。但 target 默认值若留 qio，未来 clean/release 会**静默切到未验证模式** → 按「不盲改」回退为 dio+注释，QIO 切换转入真机验证项 | 待提交 |
| P3-8/9 | .hermes/task1 untrack；cst816s 三个只写不读 static 删除 | 5a769ff |

**待真机验证**（刷 v1.0.4 后一轮过完）：
1. 语言菜单三项标签（Chinese 应正常渲染）
2. RIGHT 短按=菜单、按住 3s=关机；LEFT=菜单不回归
3. PWR 睡→PWR 醒；触摸醒→不触发幻影按键
4. ES8311：48kHz 游戏后切 44.1kHz 游戏，听音高/静音；init 日志应打出 chip ID
5. 中文 UI 标点（！。？：，）不再空白

**编译验证**：✅ 通过（2026-12-22 23:54，IDF v5.5 路径，`rg_tool.py --target esp32-s3-touch-lcd-1.54 build-img`）。
五个 app（launcher/retro-core/prboom-go/gwenesis/fmsx）全过，产物 4.7MB：
`retro-go_v1.0.3-esp32-s3-touch-lcd-1.54-17-g5a769_esp32-s3-touch-lcd-1.54.img`，
已按外仓命名规范收编为 `retro-go-v1.0.4-esp32-s3-touch-lcd-1.54.img`。
分区告警 3 条（launcher/prboom/fmsx 二进制略超分区，mkfw 自动扩容，总占用 4.69MB）属正常。
