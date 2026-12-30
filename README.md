# DroidDeck 天玑深度优化版（0.5.10-r07 / versionCode 42）

基于 DroidDeck 官方天玑离线版进行长期持续优化与二次打包的个人衍生版本，实测机型为 **REDMI K90 Max（MT6993 / 天玑 9500，12 GB）**。

> **重要提示**：本包为**联发科天玑（Dimensity / Mali / Immortalis）专用离线版**，包名 `com.droiddeck.launcher.dimensity`，**不适用于骁龙（Snapdragon）机型**。

---

## 累计优化内容

### 1. 早期持续优化（图形、兼容与稳定性）
- 长期围绕天玑闭源 Mali / Immortalis Vulkan 驱动进行兼容性调试、DXVK / 纹理内存分配与稳定性优化；
- 覆盖多引擎（Godot / Unity / Unreal / RE Engine）场景的加载与运行期排查，持续修复崩溃、黑屏和异常渲染问题。

### 2. 系统体验、加载速度与桌面修复
- **全局多线程加载优化**：默认启用全核多线程加载与调度优化，显著缩短 Godot、Unity 等游戏启动等待时间；
- **Linux 桌面鼠标可见修复**：解决天玑机型进入 Linux 桌面模式后鼠标指针不可见的问题；
- **Steam 游戏列表显示修复**：修复 DroidDeck 主界面未能正确识别并显示 Steam 已安装游戏的问题；
- **可见目录优化**：将手机存储中直接可见的 `SharedGames` 目录平滑迁移并重命名为更直观的 `VisibleGames`（旧配置与存档保持兼容）。

### 3. 专项游戏兼容修复
- **《链在一起（Chained Together）》**：修复运行闪退与 DX11 路径兼容性问题；
- **《人类一败涂地（Human: Fall Flat）》**：修复天空盒变黑问题，并改进手柄右摇杆视角控制体验；
- **《围攻（Besiege）》**：优化运行兼容性，并配合下方串流补丁修复 3D 视角右键拖动旋转。

### 4. `0.5.10-r07 (v42)` 原生 Steam 远程畅玩全链路优化（零第三方电脑软件）
- **`gamescope` 三处底层补丁**：
  1. 修正内存映射标志（`HOST_VISIBLE | HOST_COHERENT`），解决 Mali 驱动采集崩溃；
  2. 在 `dequeue_pipewire_buffer` 加入原子重入保护，消除约 47 秒 PipeWire 缓冲泄漏；
  3. 在 `libei` 绝对鼠标事件路径补发 `zwp_relative_pointer_v1` 相对位移，修复 *Besiege* 等依赖原始鼠标增量的 3D 游戏在串流下**右键拖动旋转镜头失效**的问题。
- **`libx264` NEON + DotProd + I8MM + SVE2 加速桥接**：
  - 通过 `libx264_dlhook.so`（拦截 `dlopen` 与 `dlmopen`）与 `libx264_142_neon.so` ABI 桥接层，将 Steam 内置无 SIMD 指令集的旧版 `libx264.so.142` 桥接到容器内置启用 `ARMv8 NEON DotProd I8MM SVE SVE2` 的 `/usr/lib/libx264.so.165`；
  - 独立 1558×720 NV12 基准测试编码速度提升约 **2.3 倍**（7.58 ms/帧 → 3.29 ms/帧）；
  - 已修复 64 位 AArch64 下 `x264_param_t` 尾部 4 字节对齐差异（确保 `nalu_process` 回调与切片参数完全一致），并通过 60 帧多线程原生回调、`reconfig` 与 `ffmpeg` 零错误解码验证。
- **配套 Windows USB 有线优先串流脚本**（`DroidDeck-USB-Stream-Setup-r07.zip`）：
  - 零第三方软件，基于 Windows 原生跃点数 + 防火墙局域网端口策略 + 事件触发计划任务；
  - 插上数据线并开启「USB 网络共享」后自动将 USB 网卡跃点数设为 `100`（电脑上网继续走家里宽带），并仅在非 USB 局域网/Wi-Fi 网卡屏蔽 Steam 局域网串流端口 `27031-27037`（不影响外网访问），**手机只开 Wi-Fi、关闭移动数据即可零流量走 `<1 ms` USB 直连串流**；
  - 拔掉 USB 线后自动清除规则，立即恢复普通 Wi-Fi 串流。

---

## 下载与校验

请在右侧 **Releases** 页面下载 `v0.5.10-r07` 附件：

| 文件 | 说明 |
| --- | --- |
| `DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk` | 完整离线版安装包（`versionCode=42`，`1,654,088,942` 字节，已通过 v2/v3 签名与 `zipalign` 校验） |
| `DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk.sha256` | APK 的 SHA-256 校验文件 |
| `DroidDeck-USB-Stream-Setup-r07.zip` | Windows 电脑端「零第三方软件 USB 有线优先串流」自动脚本包与使用说明 |
| `DroidDeck-r07-Source-and-Audit.zip` | `libx264` 桥接汇编源码、`build_r07.py` 与构建校验摘要 `r07-audit.json` |

APK SHA-256：
```text
f7263598ae336ad106721cd6de3e3d31e62c7de6510c312e07655be3bb8b89f3
```

Windows PowerShell 校验示例：
```powershell
Get-FileHash .\DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk -Algorithm SHA256
```

---

## 安装与使用说明

### 1. 手机端安装
- 与此前同签名版本（如 `0.5.9` / `0.5.10-r05` / `r06`）可直接原地覆盖安装，原有登录态、设置与游戏数据会保留；
- **不要**在手机与电脑共用同一账号且需要原生 Steam 远程畅玩时同时关闭 Wi-Fi 和移动数据（Steam 需要双方维持登录在线）。

### 2. 电脑端 USB 有线优先串流（可选）
1. 解压 `DroidDeck-USB-Stream-Setup-r07.zip`；
2. 双击运行 `Setup-USB-Stream-Metric.bat`，在 UAC 弹窗点击「是」授权；
3. 手机连接数据线并开启 **USB 网络共享**，保持 **Wi-Fi 开启、移动数据关闭**；
4. 电脑端 Steam 识别到手机后直接点击「流式传输」即可自动走 `<1 ms` USB 直连；拔线后自动恢复 Wi-Fi 串流。
5. 如需卸载规则并恢复默认设置，双击 `Uninstall-USB-Stream-Metric.bat` 即可。

### 3. 性能与日常建议
- 在小米「手机管家 → 游戏加速」中手动添加 DroidDeck 并开启性能模式；
- 长期插电脑有线游玩建议保持电量在 **20% 以上**（或使用带 PD 快充口的 Type-C 扩展坞），避免触发系统低电量锁频导致编码/游戏掉帧；
- 高负载 3D 游戏建议配合散热背夹将机身温度压在 45°C 以内。

---

## 声明与免责说明

1. **来源与版权**：本仓库为个人基于 DroidDeck 官方天玑离线版进行的兼容性优化、功能增强与二次打包存档。上游项目及内置开源组件（包括但不限于 `gamescope`、`PipeWire`、`x264`、`DXVK`、`Proton` / `Wine`、`FEX` 等）的版权归原作者及对应开源许可协议所有。
2. **用途限制**：本项目仅供个人学习、技术研究与同机型玩家交流使用，**不包含也不提供任何商业游戏本体、账号、破解内容或规避网络/版权保护机制的组件**。请支持正版游戏并遵守所在地区法律法规及软件许可协议。
3. **风险提示**：修改版安装包按“现状”提供，不作任何明示或暗示的担保。安装前请自行备份重要存档与数据，因使用本软件产生的任何设备异常、数据损失或账号问题由使用者自行承担。
