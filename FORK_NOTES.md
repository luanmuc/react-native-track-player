# 本 fork 的定制说明

本仓库是 `react-native-track-player` 的定制 fork，供 `lx-music-mobile`（落雪音乐）使用。

**合并上游时必须保留以下补丁**，否则 App 通知栏的相关功能会静默失效（不报错、只是不显示/不切换）。

## 分支与基线

- 开发分支：`v2`
- App 侧当前锁定的 commit：`本次提交`（由 `scripts/docs-audit.js` 规则2 校验：App 仓 `package.json` 的锁定 sha 必须等于本仓当前 HEAD；2026-12-18 播放器/焦点审计修复，包含 P1-1~P3-9 全部问题。此前基线 `3d5bae3` 为 2026-11-28 音频卸载参数补丁，同步上游 `755501df`；更早基线 `141dca5` 代次簿记、`45c384d` 音频焦点 RT-01~RT-05、`12049cd`、`b9ecdab2`（含焦点 B 方案状态机与音高桥，App 对旧 sha 保留存在性守卫）、`82e4e21` 等历史提交）
- 本文件里其余各条后面的短 sha 是**该条定制落地时的历史提交**，不是当前基线，改动时以本条为准

> 上游官方已不再维护 `v2` 分支（最新为 v5，Android 侧已重写为 Kotlin）。
> 因此本 fork **不做上游跟进**：任何上游变更都要按本文件的定制清单逐条重放，无法直接 merge。

## 定制清单

### 2026-12-18 播放器 / 音频焦点审计修复（P1-1~P3-9，当前基线）

本次修复覆盖 `work/2026-12-18-player-focus-audit/AUDIT_REPORT.md` 的全部 9 项，改动集中在 `AudioFocusPolicy` / `MusicManager` / `MusicBinder` / `MusicModule` / `src/trackPlayer.ts` 与门禁：

- **P1-1 长打断续播**：删除 `RECHECK_MAX_ATTEMPTS`。`scheduleRecheck` 在通话中不再 `abandonAudioFocus`，只续排巡检；非通话复核失败先 `RECHECK_DENIED`（收音量+暂停+保留欠账），再无限续排，通话/闹钟/长视频结束后仍可恢复。
- **P1-2 压低期间 stop/切歌**：`switchPlayback` 先撤销挂起续播并 `resetFocus()`；`onStop`/`destroy` 复位焦点、取消待办定时任务并释放焦点；`playByUser()` 先派发 `USER_PLAY` 再 `pb.play()`。
- **P1-3 压低期间用户暂停再播**：`AudioFocusPolicy.USER_PLAY` 若 `ducked` 先产出 `Action.volume(volumeBeforeDuck)` 并清 `ducked`，音量不再永久卡 25%；新增 `updateBaseVolume(float)` / `restoreDuck()` 维护恢复基准与关闭 duck 时立即还音量。
- **P2-4 用户音量与程序音量分流**：新增 `MusicModule.setUserVolume` / `MusicBinder.setUserVolume`（走 `USER_VOLUME`）；`setVolumeInternal` 在 duck 期间按 `base * AudioFocusPolicy.DUCK_RATIO` 应用并更新基准，非 duck 直接 `pb.setVolume(base)`，淡入不再顶回 100%。JS 默认导出 `setUserVolume`。
- **P2-5 USER_PLAY 生产路径**：`play()` 改走 `playByUser()`；noisy 断开改派发 `NOISY_DISCONNECTED`（关闭焦点时不发 `BUTTON_PAUSE`，仅原生暂停保留拔线安全）。
- **P2-6 缓冲中打断**：`scheduleResume` 接受 `STATE_PAUSED || STATE_CONNECTING`。
- **P2-7 活跃路由判定**：`hasExternalAudioDevice()` API 33+ 用 `getAudioDevicesForAttributes` 取活跃输出；旧 API 回退输出枚举，新增 `isExternalAudioDeviceType` 覆盖 LE/USB。
- **P2-8 焦点开关运行时更新**：`updateFocusOptions(Bundle)` 补清理——关闭 `handleAudioFocus` 释放焦点并 `resetFocus`；重新开启时重置策略并在播时补请求焦点；关闭自动续播撤销挂起续播；关闭 duck 时 `restoreDuck()` 还原音量并撤销挂起复核。JS 默认导出 `updateFocusOptions`。
- **P3-9 门禁**：`scripts/docs-audit.js` 规则2 改为真实比对本仓 HEAD 与 App 锁定 sha（支持 `本次提交` 自指），红项 `process.exit(1)`；符号表扩到 21 个（新增 `playByUser` / `updateFocusOptions`，`setUserVolume` 增列 MusicModule / trackPlayer.ts）。
- **门禁与验证**：`check_audio_focus_policy` 67→**85 条**；变异测试 7 条全抓（M2 改为 `USER_PLAY` 去掉 duck 恢复块）；`check_pending_slots` 24/0、`check_resume_cancel_callsites` 9/9、`check_truth_gates` 4/0、Java 语法 19 文件 / 0 错、`yarn typecheck` rc=0；`FocusFixProbe` 7 项 PASS、`fix_wiring_probe.py` ALL PASS。版本 **2.1.2-lx.6**。

### 音频卸载参数（2026-11-28，同步上游 `755501df`）

- **原写法**：只有 `audioOffload=true` 才设置 `TrackSelectionParameters`，且带 `setIsSpeedChangeSupportRequired(true)`——要求音轨支持变速。
- **问题**：开卸载时，部分设备/编码挑不到满足「支持变速」的音轨，表现为没声音/播放失败或被降级；这正是 App 侧 v1.9.3 又把卸载默认关掉的原因之一。
- **现写法**：无论开关都显式设置一次参数——开时 `AUDIO_OFFLOAD_MODE_ENABLED`，关时 `AUDIO_OFFLOAD_MODE_DISABLED`；`setIsGaplessSupportRequired` / `setIsSpeedChangeSupportRequired` 两个约束注释掉。
- **等价性**：App 默认传 `audioOffload:false`；media3 1.8.0 的 `AudioOffloadPreferences` 默认也是 DISABLED，因此默认用户行为不变，仅改善「手动开卸载」的兼容性。
- **验证方式**：与上游 `755501df` 逐行比对语义一致（media3 版本同为 1.8.0，常量存在性由上游同版本构建背书）；Java 侧无本地 SDK，最终以 App CI 的 Android 编译 + 开/关卸载真机各一轮为准。


### audioSessionId 桥方法（b161 需求，`4e2cb01` 之后新增）

- `ExoPlayback.getAudioSessionId()`：media3 的 `Player` 接口没有此方法，只有 `ExoPlayer` 有 → `instanceof` 判断后调用；未建立会话返回 `C.AUDIO_SESSION_ID_UNSET`（0）。
- `MusicModule.getAudioSessionId` 走 `waitForConnection`。
- 用途：App 侧系统均衡器（`android.media.audiofx.Equalizer`）必须挂在这个会话上才生效。
- **验证方式**：用真实 media3 1.8.0 aar + android.jar 35 对方法体逐字复刻做 javac 编译探针（RC=0），不是「看着像对」。


### 音高桥方法（b160 需求，`b9ecdab2` 之后新增）

- `ExoPlayback` 新增 `getPitch()` / `setPitch(float)`：`PlaybackParameters` 的 speed 与 pitch 是两个独立维度，`setPitch` 必须沿用当前 speed、`setRate` 必须沿用当前 pitch，否则单纯调音高会把语速设置抹掉（反之亦然）。
- `MusicModule` 新增 `@ReactMethod setPitch` / `getPitch`，走 `waitForConnection`（连接前调用会被排队，不会写空内核）。
- JS 层 `src/trackPlayer.ts` 新增 `setPitch` / `getPitch`，与 `setRate` 同构（`isSetupedPlayer` 未就绪时早退）。
- 上游 npm 版（2.1.2）没有这几个方法，App 侧 `setPlaybackPitch` 对 `setPitch` 做了**存在性守卫**：装旧包时静默跳过、不崩；装本 fork 后自动生效。


### 审计包修复（2026-11-16）

- `Track.queueId`：由 `System.currentTimeMillis()` 改为进程内 `AtomicLong` 自增 —— 批量 add 同一毫秒会产生重复 `queueId`，通知栏/队列项 的 id 会撞。
- `MusicService.onStartCommand`：`manager` / `handler` 改为判空复用 —— 原实现每次 start 都 `new MusicManager`，旧实例要到 `onDestroy` 才释放，多次 start 会泄漏（音符/播放器各持一份）。
- `MusicManager` 音频焦点恢复条件：`getState() != 3` → `getState() == PlaybackStateCompat.STATE_PAUSED` —— 两套常量同名不同值（`PlaybackStateCompat.PLAYING=3` vs media3 `Player.STATE_READY=3`），原写法在 `BUFFERING/IDLE/ENDED` 时也会误续播；只在「确实还在暂停」时恢复，与注释意图一致。
- `MetadataManager.setLyricButtonActive` / `setRepeatMode` 的 `getState() == 3` 同样换成 `PlaybackStateCompat.STATE_PLAYING`（同一类魔法数，三处一起清）。
- `ExoPlayback.lastKnownPosition`：`C.INDEX_UNSET`（int -1）→ `-1L` —— 明确 long 类型意图，避免 `-1` 被当合法位置的歧义。
- `package.json` 的 `postversion` 不再自动 `git push && git push --tags`，改为提示人工确认（`npm version` 曾会把版本提交直接推到远端）。
- `android/build.gradle`：`track-player.json` 机制恢复（原被整段注释，文档却还在教用户配）；默认仍 `dash/hls/smoothstreaming=false`，只有配置文件存在才覆盖。
- `Track` 的 dash/hls/smoothstreaming 分支加 `Class.forName` 可用性判断，缺失时降级 progressive（此前 `compileOnly` 依赖在关闭态下会 `NoClassDefFoundError`）。
- `android/build.gradle` 的 AGP 由 `7.0.4` 对齐到消费方 App 的 `8.6.1`（7.0.4 不支持 `namespace` DSL，独立构建会直接失败）。
- `package.json` 版本改为 `2.1.2-lx.N`（不再恒等 2.1.2），仍以 commit sha 作为 App 侧锁定依据。

> 以上均为 Java 侧改动，本机无 Android SDK，**只做静态复查，未编译**。可编译环境需补跑 `./gradlew assembleRelease`。

### 音频焦点（B54 基线 `01f34b15`）

- `requestAudioFocus` 加幂等：原实现每次播放都重复请求，焦点栈累积会触发系统下发 `LOSS`，`stop()` 把刚开始的播放打断，表现为点播放一直停在缓冲态
- `AUDIOFOCUS_LOSS` 由 `stop()` 改为 `pause()`，不再把进度归零，同时复位鸭子音量
- 关闭 media3 内置的 AudioFocusManager，避免与自实现的双重持有、互发 `LOSS`
- 打断结束的自动续播**不得覆盖用户的主动暂停**（`userPausedDuringInterrupt`）：只看 `getState()` 区分不出「系统打断暂停」和「用户按了暂停」，两者都是 `STATE_PAUSED(2)`，旧写法会让用户刚按暂停、通话一结束音乐又响起来。用户暂停统一走 `MusicManager.pauseByUser()`
- 拔耳机（`ACTION_AUDIO_BECOMING_NOISY`）除了暂停，还要**先复位鸭子音量**，否则拔线前若正在压低，音量会一直停在 20%；同时按「用户主动暂停」记录，避免打断结束时从扬声器外放

### 音频焦点状态机（B 方案，2026-11-18）

把「打断前是什么样」从两个布尔升级成显式状态机，原因是单布尔表达不了交叉态：缓冲中被打断、连续两次打断、打断期间用户改音量、通话中拔耳机——这些在旧实现里分别表现为"不续播/续播丢失/音量被旧值覆盖/挂断外放"。

- 新增 `service/focus/AudioFocusPolicy.java`：**零 Android 依赖**的纯逻辑类，输入「事件 + 播放器快照」，输出**动作列表**；4 个焦点回调、用户暂停/播放/改音量、拔线、销毁全部走它。
- `MusicManager` 退化为采集与执行：`dispatch(event)` → `execute(actions)`，不再自己判断要不要续播。
- 修掉的 6 条：
  - **R1** `onPlay` 不再"焦点申请失败也照播"（`requestAudioFocus` 返回 boolean，失败走 `FOCUS_DENIED` → 暂停 + 告警日志）；
  - **R2** 续播欠账改**累积**（`resumePending |= 意图在播`），连续两次打断不再丢；
  - **R3** "意图在播"包含 `BUFFERING/CONNECTING` 与 `playWhenReady`，缓冲中被打断也能续播；
  - **R4** 永久丢失的动作顺序改为**先 PAUSE 再 ABANDON**；
  - **R5** `destroy()` 补 `SERVICE_DESTROY`（释放焦点 + 复位状态），原来这段是注释掉的；
  - **R6** 用户改音量走 `MusicManager.setUserVolume()` → 策略清掉"鸭子待恢复"，GAIN 不再用旧值覆盖。
- 另外两条策略级修正：`CAN_DUCK` 只在**真正在播**时才改音量（暂停态收到 CAN_DUCK 不再把音量改成 20% 卡住）；鸭子目标改**比例**（`音量×0.25`）而非绝对 `0.2`。
- `onPause()` 不再注销 `noisyReceiver`（注销统一放 `onStop`/`destroy`），否则通话中拔耳机没人拦，挂断续播会从扬声器外放。
- 门禁：`scripts/check_audio_focus_policy.js` —— javac 编译「策略类 + 场景 runner」后跑断言，覆盖主路径、R1~R6、连续打断、鸭子中被打断、拔线、销毁复位、两个子开关，共 **67 条**（2026-11-19 由 28 条扩充到 37 条；2026-11-20 短打断分级扩到 58 条，通用性补修再扩到 67 条；2026-12-18 审计修复扩到 **85 条**，新增用例见上）；静态断言禁止策略类引入 `android.*` 与裸数字状态比较。
- **2026-11-19 通读补修 5 条 P1（RT-01~RT-05）**，门禁用例同步扩到 **37 条**：
  - **RT-01 / RT-04 续播窗口不可撤销**（同源）：`A_SCHEDULE_RESUME` 的 `postDelayed` 返回值原来被丢弃，`pause()`/`stop()`/`reset()`/`switchPlayback()` 都无法撤销已排队的续播 → 500ms 内用户按暂停会被到点的 `play()` 覆盖。改为 `MusicManager.scheduleResume()` 保存 `pendingResume` 句柄 + `cancelPendingResume()`，并在 `dispatch()` 的 `USER_PAUSE`/`USER_PLAY`、`switchPlayback()`、`MusicModule.reset()`、`MusicModule.stop()` 四处撤销。
  - **RT-02 连续打断抹掉用户暂停意愿**：`LOSS_TRANSIENT` 原来无条件 `userPaused = false`（`resumePending` 是累积、`userPaused` 却清零）。场景「来电 → 通话中点暂停 → 导航播报再打断 → 挂断」会复活播放。改为与 `resumePending` 一致的累积语义，清零点只保留在 `USER_PLAY`。
  - **RT-03 三个焦点开关只在 `setupPlayer` 读一次**：`handleAudioFocus` / `autoResumeAfterInterrupt` / `duckOnTransientDuck` 不在 `updateOptions` 里，设置页改了不重建播放器就不生效。新增 `MusicManager.updateFocusOptions(Bundle)`（只覆盖 bundle 里显式给出的键，避免 App 不传时把已关的开关回退成默认 `true`），由 `MusicBinder.updateOptions()` 调用。
  - **RT-05 `reset()` 不恢复被压低的音量**：`AudioFocusPolicy.reset()` 清掉 `ducked` 与 `volumeBeforeDuck` 却不产出恢复动作，DUCKED 期间调用会让音量永久卡在 25%。新增 `MusicManager.resetFocus()`（先 `pb.setVolume(getVolumeBeforeDuck())` 再 `reset()`），由 `MusicModule.reset()` 调用。
  - 门禁新增 9 条用例：RT-02 的「第二次打断后意愿保留 / GAIN 不续播」+ 三条对照（无用户暂停仍续播、USER_PLAY 清标记、清空后新一轮照常续播）+ RT-05 的三条（`isDucked` / `volumeBeforeDuck` / DUCK 产出压低动作）。红-绿已验：换成修复前的策略类跑同一套用例，RT-02 两条必红（`12 passed / 2 failed`），修复后 `37 passed / 0 failed`。
- **`check-java-syntax.js` 补 `-sourcepath`（2026-11-19）**：原实现逐文件 `javac` 且不给源码根，同包引用解析不到时会级联出误导性的 `illegal parenthesized expression`（`MusicManager.execute()` 的 `switch (action.type)` 就因此长期被判红）。加 `-sourcepath <java 源码根>` 后误报消失（5854 条类路径缺失仍按预期不判红），并用「注入缺分号」做过变异验证，确认仍能抓到真语法错误。

### 短打断分级与兜底复核（2026-11-20）

真机反馈：蓝牙耳机听歌时来一条微信消息，音乐被**暂停**且**不再自动恢复**（提示音只响一秒）。定位到三个缺口，全部落在「把极短打断当成完整通话打断」这一类：

- **缺口一：`LOSS_TRANSIENT` 一律暂停**。通知音/提示音只要响一秒，播放器就 `PAUSE`，然后**干等 `AUDIOFOCUS_GAIN`**。而 GAIN `只在对方调用 `abandonAudioFocus` 时才会下发：对方不还（厂商 ROM 常见），音乐就永久停在暂停态。旧实现没有任何兜底。
- **缺口二：`CAN_DUCK` 之后没有收尾**。代码注释自己写了「很多导航实现只发 CAN_DUCK 不发 GAIN，音量会一直卡在低位」，但并没有对应机制。
- **缺口三：`NOISY_DISCONNECTED` 一律按拔线处理**。蓝牙路由抖动也会发 `ACTION_AUDIO_BECOMING_NOISY`，此时设备其实还连着，却被置 `userPaused = true` + 清欠账 → **永久不恢复**。

改法（`AudioFocusPolicy.java` + `MusicManager.java`）：

- `Snapshot` 新增两个字段：`inCall`（`AudioManager.getMode()` ∈ {IN_CALL, IN_COMMUNICATION, RINGTONE}）与 `externalDevice`（输出设备里是否有蓝牙 A2DP/SCO、有线耳机、USB 耳机）。4 参构造保留，默认 `inCall=true`、`externalDevice=false`（保守按通话 + 已断开处理，旧用例语义不变）。
- `LOSS_TRANSIENT` 分级：**非通话且真在出声** → 压低继续播（`音量×0.25`，与导航同语义），不暂停；**通话中或缓冲中** → 照旧暂停。两条分支都排一次兜底复核。
- 新增事件 `FOCUS_RECHECK` 与动作 `A_SCHEDULE_RECHECK`。`MusicManager.scheduleRecheck()` 用 `RECHECK_DELAY_MS = 3000` 到点后**先 `abandonAudioFocus()` 再 `requestAudioFocus()`**——`hasAudioFocus` 只是本地记账，对方不还时它仍是 `true`，直接 request 是空操作。重申请成功回灌 `FOCUS_RECHECK`：收回被压低的音量、按欠账续播（`userPaused` 时不续播）；~~失败最多重试 `RECHECK_MAX_ATTEMPTS = 2` 次，避免对方长期占用时无休止自我打断~~（2026-12-18 已取消上限：通话中不放弃焦点，非通话复核失败持续续排，见上）。
- `LOSS_CAN_DUCK` 也排兜底复核，治「导航只发 CAN_DUCK 不发 GAIN → 音量卡在 25%」。
- `NOISY_DISCONNECTED` 减严：`externalDevice == true`（设备还在位）只收回被压低的音量，**不暂停、不清欠账、不置 `userPaused`**，且**不改 phase**（欠账留给 GAIN/复核收尾）；`false` 才走原来的「暂停 + 不续播」。
- `GAIN` 到达、`USER_PAUSE`/`USER_PLAY`、`resetFocus()`、`onStop()` 都补 `cancelPendingRecheck()`，避免已不需要的复核把状态改回去。
- 门禁用例 37 → **58 条**，新增 21 条：短打断分级三组（非通话压低不暂停 / 通话仍暂停 / 缓冲中保守暂停）、兜底复核四组（DUCKED 收音量不续播、INTERRUPTED 到点续播、用户暂停过不续播、NORMAL 态空操作）、`CAN_DUCK` 排复核、路由抖动四组（不暂停 / 不清欠账 / 不置用户暂停 / 之后仍能恢复）、以及复核延时与压低系数断言。当前 **67 passed / 0 failed**。

### 通用性补修（2026-11-20，第二轮）

第一轮只针对「蓝牙耳机 + 微信提示音」这一个组合，用户要求**所有场景通用**并主动排查同类缺陷。逐条通读执行链路后又挖出 5 条，全部与设备类型无关，任何场景都会踩：

- **G1 长占用场景仍以低音量出声**（P1）。第一轮的兜底复核只在「申请成功」时收尾，**申请失败仍留在 DUCKED 态**并继续以 25% 音量播。闹钟、长通话、长视频这类长时间占用焦点时，表现为「闹钟在响、音乐也在响（小声）」。修法：新增 `Event.RECHECK_DENIED`，复核失败先 dispatch 它 → 收音量 + 暂停 + **保留欠账**；之后对方释放，`GAIN` 或下一次复核成功再把欠账兑现。~~重试仍限 `RECHECK_MAX_ATTEMPTS`~~（2026-12-18 已改为持续复核直至焦点归还，见上）。
- **G2 压低期间用户点播放 → 音量永久卡 25%**（P1）。`USER_PLAY` 把 `phase` 清成 `NORMAL` 但没清 `ducked`，而 `FOCUS_RECHECK` 原来「`phase == NORMAL` 直接 return」，于是 `ducked` 与 `volumeBeforeDuck` 悬空，音量一直停在压低值。修法：`FOCUS_RECHECK` 只在 `phase == LOST` 短路；先收音量，再按 `phase` 决定是否续播。
- **G3 连续两次 `LOSS_TRANSIENT` 会二次压低**（P2）。第一轮的 duck 分支每次都会 `SET_VOLUME(snap.volume × 0.25)`，第二次时 `snap.volume` 已是 25% → 叠到 **6.25%**。修法：`SET_VOLUME` 只在 `!ducked` 时产出一次，`volumeBeforeDuck` 不被覆盖。
- **G4 `BECOMING_NOISY` 判定线不准**（P1，安全相关）。第一轮只用 `getDevices(GET_DEVICES_OUTPUTS)` 枚举，两个问题：①漏掉 LE Audio 耳机（`TYPE_BLE_HEADSET` / `TYPE_BLE_SPEAKER`，API 31 起）；②枚举会把「已配对但未激活」的设备也算进来，真断线时误判为「在位」→ 不暂停 → **声音从扬声器外放**。修法：先用 `isBluetoothA2dpOn` / `isBluetoothScoOn` / `isWiredHeadsetOn`（deprecated 但反映**当前路由**）判定，再枚举兜底并补 LE / `TYPE_USB_ACCESSORY`；任何异常按「不在位」处理（宁暂停不外放）。
- **G5 淡入的每一帧都在冒充「用户改音量」**（历史基线；2026-12-18 App 设置页已加用户音量控件，滑块走 `setUserVolume`，程序音量走 `setVolume`，二者彻底分流）（P1）。App 用 `TrackPlayer.setVolume` 做逐帧淡入（`src/core/player/volumeFade.ts`），而 `MusicModule.setVolume` → `MusicBinder.setUserVolume` → `Event.USER_VOLUME`。于是每次开始播放/切歌，策略都认为「用户接管了音量」并清掉 `ducked`——**打断时压根压不下去**，或压低后被淡入顶回全音量。~~App 侧没有用户可调的 `player.volume` 控件~~（历史：当时用户只调系统媒体音量；2026-12-18 起 App 滑块改走 `setUserVolume`，程序淡入走 `setVolume` 独立桥）。修法：`MusicModule.setVolume` 改走新增的 `MusicBinder.setProgrammaticVolume` → `MusicManager.setVolumeInternal`（只 `pb.setVolume`，不 dispatch）；`setUserVolume` 保留给未来真的音量控件。`docs-audit` 定制符号表同步加 `setProgrammaticVolume` / `setVolumeInternal`（17 → 19 个符号）。
- 门禁再扩 9 条（58 → **67**）：二次打断不重复压低 + 原始音量不被覆盖、`USER_PLAY` 后复核仍收音量、`RECHECK_DENIED` 的降级暂停 / 收音量 / 欠账保留 / 释放后恢复、长占用期间用户暂停不复活。

**覆盖范围（这轮之后对所有场景生效）**：外放、有线耳机、USB/Type-C 耳机、蓝牙 A2DP、LE Audio 耳机、蓝牙音箱，以及通话、微信语音、导航播报、闹钟、其他播放器接管、投屏切换。

### 变异测试自动化与 CI 执行点（2026-11-21）

**背景**：本仓的判据此前只在本地跑——CI 只做三平台 build，改坏 java 或删断言能绿着推上去；P6「红证」也只是 `STRESS_PLAN` 里的一行文档，从未自动化。

- **新增 `scripts/mutation-test.js`**：把策略与代次簿记的 7 条关键判据分别改坏（M1 二次压低守卫、M2 USER_PLAY 不恢复 duck 音量、M3 长占用仍续播、M4 欠账覆盖非累积、M5~M7 代次簿记），要求「编译通过但断言变红」；每条改完用原文覆写还原，收尾复跑基线必须回 **85/0** 与 24/0。任一变异存活即红——单次约 9s，接进 CI 常跑。
- **作废旧 M1~M3（重要纠正）**：原表三条变异点在 `MusicManager`（`dispatch()` 撤销续播、`resetFocus()` 恢复音量），而 67 条断言测的是 `AudioFocusPolicy` 纯逻辑类，**根本不经过 `MusicManager`**。实测删掉 `dispatch()` 的 `cancelPendingResume()` → 仍 67/0；删掉 `resetFocus()` 的 `setVolume` → 仍 67/0。这两条从来不是有效红证，是文档写着「已验证」但从未真跑留下的。覆盖 `MusicManager` 行为需要 Handler/Playback 桩，已记为后续项。
- **`check_audio_focus_policy.js` 改 `spawnSync`**：原来断言红时 java 非 0 退出会让 `execFileSync` 抛异常，输出只有笼统的「runner 执行失败」；现在能报「65 通过 / 2 失败」。runner 的用例抛异常也计一条失败并照常输出结果行，不再让整个门禁只说「崩了」。
- **CI**：`.github/workflows/quality-gates.yml` 新建（`push`/`pull_request`，Temurin 17 + Node 22），step 依次音频焦点断言 / **变异测试** / Java 语法 / 口径门禁 / 文档巡检；文档巡检额外 checkout 公开的 App 仓到 `.app` 并经 `LX_APP_ROOT` 注入，让「App 锁定 sha」这条**跨仓断言在云端也真校验**。实跑 **53s** 全绿。
- **`platform-validation.yml` 重整**：Node 12.18.3 在 darwin-arm64 无构建、`c-hive/gha-yarn-cache@v1` 的 cache API 常年 503、`actions/cache@v2` 被 GitHub 强制禁用 → push 只跑 `library-build`（yarn install + yarn build），三平台 example 构建改 `workflow_dispatch` 手动。

### 续播撤销的代次簿记（2026-11-21）

**问题**：RT-01/RT-04 修复时把 `postDelayed` 的句柄存了起来、在 9 处调用点撤销，但 `Handler.removeCallbacks()` **对已经离开队列、正在执行的任务无效**。用户暂停与到点 `play()` 之间只有 500ms，一旦任务已经开始执行，撤销就形同虚设——这条链路上「调用点齐全」只能防「忘了调」，防不住时序竞态。

**做法**：新增纯逻辑类 `service/focus/PendingSlots.java`（零 Android 依赖，可在 JVM 上单测）：

- `armResume()` / `armRecheck()` 返回**新代次号**，**任何更早的代次立即失效**（同种任务只保留最新一条）。
- 任务到点第一句就是 `if (!pendingSlots.isResumeCurrent(token)) return;`——不再问 Handler，改问「我还是当前那一条吗」。
- `cancelPendingResume()` / `cancelPendingRecheck()` **先 `disarm` 再 `removeCallbacks`**：即使 remove 拦不住已开始执行的任务，到点也会被挡回。
- `disarmXxx()` 返回被废掉的 token（供 `removeCallbacks` 用）；`reset()` 在销毁/复位时清空两者。

`MusicManager` 的 `pendingResume` / `pendingRecheck` 都改成「字段 + token」双轨；`scheduleResume` / `scheduleRecheck` 各自 `arm` 一次。

**门禁**：`scripts/check_pending_slots.js`，**24 条**断言（初始无效 / 排一次有效 / 二次排队旧失效 / disarm 返回 token 且失效 / 重复 disarm 不复活 / 撤销后重排 / 两任务互不干扰 / reset 全清 / 跨类型代次号不重复）。`scripts/check_resume_cancel_callsites.js` 守 9 处调用点（静态契约）。两者都已进 `quality-gates.yml`；`mutation-test.js` 覆盖策略 4 条 + 代次 3 条共 **7 条变异体**，全部被抓。

### 通知栏基础参数（`01f34b15`）

- `quality` / `subSource` 在 track bundle 中被读取并注入通知栏，此前 Java 侧恒为 `null`
- `displayTitle` / `displayArtist` 拼接前判空，避免出现 `"null [FLAC]"` / `"null · xxx"`

### 歌词按钮（`01f34b15`）

- 新增「词」按钮，Action 走 `ACTION_TOGGLE_DESKTOP_LYRIC`，点击后 emit `remote-toggle-desktop-lyric`
- `setLyricButtonActive` 控制图标白/灰：`lyric`（纯白 alpha=255）/ `lyric_inactive`（纯白 alpha=102）

### 标题与艺术家行（`e9585c96`）

- `TrackMetadata.toMediaMetadata()`：标题只放歌名，不再挂音质后缀
- 艺术家行用 `StringBuilder` 依次追加 `" · " + subSource`、`" · " + quality`，缺项自动跳过
- 效果：标题「黄昏」/ 艺术家「周传雄 · 树音 · FLAC」

### 播放模式按钮（`ca72e89d`）

- 在「词」按钮之后追加一个模式按钮，requestCode 201，Action 走 `ACTION_CYCLE_REPEAT`，点击后 emit `remote-cycle-repeat`
- 新增 `setNotificationRepeatMode(int)`：`0`=顺序 `1`=列表循环 `2`=单曲循环 `3`=随机
- 图标 4 套 × 5 密度，统一白色 alpha=102（与「词」关闭态一致，不做白灰二态）
- 原生侧 `if (repeatMode == mode) return` 去重，防止连点重复刷通知

### PendingIntent 加固（`87bf38ba` 起，审计 `a0b2a87` 补 requestCode 0）

- 两处 `PendingIntent.getService`（requestCode 200 / 201）补 `FLAG_IMMUTABLE`
- 点通知打开 App 的 `PendingIntent.getActivity`（requestCode 0）同样补上 `FLAG_IMMUTABLE`——这处原先漏了，targetSdk 升 31+ 时创建即抛 `IllegalArgumentException`，建通知直接崩
- minSdk 21，用 `Build.VERSION.SDK_INT >= 23` 判断兼容；targetSdk 升到 31+ 前必须保留

### 服务导出面加固（审计 `a0b2a87` 新增）

- `MusicService` 必须 `exported="true"`（系统媒体键经 `MediaButtonReceiver` 转发进来），但两个自定义 action 走的是同一个服务，导出后任何第三方 App 都能 `startService` 伪造「切播放模式」「开关桌面歌词」
- 用 `signature` 级自定义权限 `com.guichaguri.trackplayer.permission.PLAYER_CONTROL` 收回：库 manifest 里同时声明 `<permission>` 与 `<uses-permission>`，缺后者连同签名的本 App 都调不进来

## 验证方式（2026-11-07 决定，勿反复纠结）

- **唯一验证入口：App 仓库的 release CI**（`luanmuc/mobile-app` 的 `.github/workflows/release.yml`）。它的 gradle 直接编译 `node_modules/react-native-track-player/android` 下的 Java 源码，产物就是用户装的包，是最贴近真实消费链路的验证。
- **本 fork 自带的 `platform-validation.yml` 刻意不启用**。fork 仓库需 owner 到 `/actions/enable` 手动确认后才允许跑 workflow（API 会显示 `enabled: true`，但 `workflow_runs` 恒为 0，这是 fork 特有的安全默认）。不启用的理由：
  1. 它验的是 fork 自带的 example 工程（`example/android ./gradlew assembleDebug`），跟 App 实际消费的链路不是一条，它绿了不代表 App 编得过；
  2. 它还带 iOS / Windows 两个 job，跑在 `macos-latest` + 老 simulator 配置上，大概率长期红，变成噪音；
  3. fork 的任何改动都要升 App 的 lock 才对用户生效，App 编译本来就是必经环节，多一套 CI 是重复建设。
- 所以：**推送本 fork 后看到 Actions 一个 run 都没有，是预期状态，不是故障**。要验证就走「升 App lock → push master → 看 Build workflow 的 Android job」。
- **唯一例外**：若将来需要在不碰 App 的情况下独立验本 fork，先把 workflow 精简成只编 Android library 的 AAR（仓库根 `android/` 下 `./gradlew assembleRelease`，不依赖 example 工程），再去 `/actions/enable` 启用；上游原版那个三平台 workflow 不要直接开。

## 文件索引

| 文件 | 改了什么 |
|---|---|
| `android/.../service/metadata/MetadataManager.java` | 词按钮、模式按钮、`repeatMode` 字段与 `setRepeatMode`、两处 PendingIntent |
| `android/.../service/models/TrackMetadata.java` | `toMediaMetadata()` 标题与艺术家行拼接 |
| `android/.../service/MusicService.java` | `ACTION_TOGGLE_DESKTOP_LYRIC` / `ACTION_CYCLE_REPEAT` 常量与 `onStartCommand` 分支、音频焦点幂等 |
| `android/.../module/MusicEvents.java` | `BUTTON_TOGGLE_DESKTOP_LYRIC` / `BUTTON_CYCLE_REPEAT` 事件名 |
| `android/.../module/MusicModule.java` | `@ReactMethod setNotificationRepeatMode` |
| `android/.../service/MusicBinder.java` | `setRepeatMode(int)` 转发 |
| `src/interfaces.ts` / `src/trackPlayer.ts` | `RemoteCycleRepeat` 事件类型、`setNotificationRepeatMode` 导出 |
| `android/src/main/res/drawable-*/notify_mode_{order,loop,single,random}.png` | 20 张模式图标 |

## 升级上游时注意

1. `MetadataManager.updatePlayback(boolean playing)` 里有两处自定义 `builder.mActions.add`，上游重构 action 构建时最容易丢
2. `MusicService.onStartCommand` 有三个定制分支（媒体键 / 词 / 模式），顺序敏感，上游插入新分支时逐个核对
3. 导出名必须是 `setNotificationRepeatMode`——上游自带 `setRepeatMode(mode: RepeatMode)`，重名会导致导出冲突
4. requestCode 200 与 201 已被占用，新增按钮别复用。另外 requestCode 0（点通知开 App）也要保持 `FLAG_IMMUTABLE`，三处一起看
5. 模式图标的 alpha 必须与 `lyric_inactive` 一致（102），否则在通知栏里深浅不一
6. **暂停只能走 `MusicManager.pauseByUser()`**（或 emit 前先 `markUserPaused()`）。上游若新增"直接 `playback.pause()`"的入口，会让焦点打断逻辑把这次用户暂停当成"等待恢复"，通话结束后自动续播
7. `MusicBinder.getPlayback()` 会**懒创建**一个空 Bundle 的播放器（全部默认选项）。别在 `setupPlayer` 之前调它，否则定制开关会被默认值覆盖
8. `MusicService` 上的 `PLAYER_CONTROL` 权限别删：删了服务就重新对外裸奔（第三方能伪造两个自定义 action）

## 文档一致性闸门（本 fork 唯一自动机制）

本 fork 不启用自带 CI，因此文档同步靠两层，都在本地：

| 层 | 命令 | 覆盖 |
|---|---|---|
| 可计算项（4 条） | `node scripts/docs-audit.js` | 模式图标张数 / App 侧锁定 sha（跨仓读 App `package.json`）/ `PLAYER_CONTROL` 三处声明 / 4 个定制符号存在性 |
| 行为语义 | `docs/DOC_SEMANTIC_CHECKLIST.md` 逐项人工过 | 模式映射含义、暂停语义、音质透传、上游合并注意事项 |
| 推送前闸门 | `scripts/hooks/pre-push` | 本仓 `docs-audit` 出现 🔴 时拒绝 `git push` |

安装（每个 clone 只需一次）：

```bash
git config core.hooksPath scripts/hooks   # 提交时自动打印红/黄项
```

跨仓检查需要兄弟仓可读：`docs-audit.js` 会去读 `../lx-music-mobile/package.json`，本地无该目录时该条显示 ⚪ 跳过。

### 本地语法检查

`scripts/check-java-syntax.js`（`npm run check:java`）：只判语法，把 Android/media3 依赖缺失的报错归为噪声。
目的是把「少分号 / 括号不配对」这类错误从 CI 的 15 分钟反馈里挪到本地 5 秒，不替代 CI 编译。
