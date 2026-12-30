DroidDeck 天玑深度优化版（0.5.10-r07，versionCode 42）

基于 DroidDeck 官方天玑离线版进行长期持续优化与二次打包的个人衍生版本，实测机型为 REDMI K90 Max（MT6993 / 天玑 9500，12 GB）。

重要提示：本包为联发科天玑（Dimensity / Mali / Immortalis）专用离线版，包名 com.droiddeck.launcher.dimensity，不适用于骁龙（Snapdragon）机型。


一、已实测与针对性优化的游戏（覆盖 RE Engine、Godot、Unity、Unreal）

1. 《生化危机 2 重制版（Resident Evil 2）》：内置平衡与显存优化档位。
2. 《掘地求狗（Pratfall）》：修复小游戏黑屏、分批资源预热与 Godot 加载提速。
3. 《Mayday Airways》：修复多倍插帧（Win-FG 2x/4x）画面帧绑定与相邻帧异常亮度跳变，支持单游戏原始帧切换。
4. 《这是谐音梗》：优化菜单触控遮挡，支持关闭虚拟手柄时保留键盘与菜单按钮并避免点击穿透。
5. 台球类 Godot 游戏（内嵌 PCK）：支持内嵌 PCK 自动识别与 Godot FEX 免 TSO 屏障快速加载。
6. 《空洞骑士：丝之歌（Hollow Knight: Silksong）》：天玑实机与原生 Steam 有线串流实测运行稳定。
7. 《链在一起（Chained Together）》：修复闪退，内置 DX11 路径、BC1/BC3/BC7 2:1 池化纹理压缩（ct-pooled-bc137）与专用 DXVK 配置。
8. 《人类一败涂地（Human: Fall Flat）》：修复天空盒变黑（非实体多边形绘制修复），并优化手柄与触控右摇杆视角控制。
9. 《围攻（Besiege）》：内置 BC1/BC3/BC7 池化压缩与多线程着色器编译配置，并修复串流下右键拖动旋转镜头。


二、通用底层与系统级长期优化（所有游戏共享受益）

1. 图形与内存层
长期围绕天玑闭源 Mali / Immortalis Vulkan 驱动进行兼容性调试，支持离线图形包校验与版本化复用、BC1 RGB 兼容、受管图形分流（Unity 与 Godot 4）；内置可选通用池化纹理压缩开关（DROIDDECK_BC_POOLED_BC137=1）；宿主合成器采用局部数组降低逐帧分配，并支持可选 Android ADPF 性能提示（DROIDDECK_ADPF）。

2. 插帧与输入层
支持多倍插帧独立帧绑定与运动估计复用、单游戏原生帧开关（DROIDDECK_NATIVE_FRAMES=1）、关闭虚拟手柄时保留键盘与菜单按钮并防止点击穿透；同时修复天玑机型进入 Linux 桌面模式后鼠标指针不可见的问题。

3. 游戏库与加载层
支持 Godot 内嵌 PCK 自动识别、全核多线程快速加载优化，缩短游戏启动等待时间；修复 DroidDeck 主界面未能正确显示 Steam 已安装游戏的问题；将手机存储中直接可见的游戏目录统一命名为更直观的 VisibleGames，原有配置与存档保持兼容。

4. 原生 Steam 远程畅玩全链路优化（零第三方电脑软件）
（1）gamescope 三处底层补丁：修正内存映射标志（HOST_VISIBLE 与 HOST_COHERENT），解决 Mali 驱动采集崩溃；在 dequeue_pipewire_buffer 加入原子重入保护，消除约 47 秒的 PipeWire 缓冲泄漏；在 libei 绝对鼠标事件路径补发相对位移事件，修复《围攻》等依赖原始鼠标增量的 3D 游戏在串流时右键拖动旋转镜头失效的问题。
（2）libx264 硬件指令集桥接加速：通过 libx264_dlhook.so（拦截 dlopen 与 dlmopen）和 libx264_142_neon.so 桥接层，将 Steam 内置无向量加速的旧版 libx264.so.142 桥接到容器内置启用 ARMv8 NEON、DotProd、I8MM 与 SVE2 的 libx264.so.165；在 1558x720 NV12 基准测试中编码速度提升约 2.3 倍（7.58 ms 每帧缩短到 3.29 ms 每帧），并正确对齐 64 位参数结构尾部，通过 60 帧多线程回调、动态改码率与 ffmpeg 零错误解码验证。
（3）配套 Windows USB 有线优先串流脚本（DroidDeck-USB-Stream-Setup-r07.zip）：不依赖任何第三方软件，基于 Windows 原生跃点数、防火墙局域网端口策略和事件触发计划任务。插上数据线并开启 USB 网络共享后，自动把 USB 网卡跃点数设为 100（电脑上网继续走家里宽带），并仅在非 USB 局域网和 Wi-Fi 网卡上屏蔽 Steam 局域网串流端口 27031 到 27037（不影响外网访问），手机只需开 Wi-Fi、关闭移动数据即可零流量走低于 1 ms 的 USB 直连串流；拔掉数据线后自动清除规则并立即恢复普通 Wi-Fi 串流。


三、下载与校验

请在右侧 Releases 页面下载 v0.5.10-r07 的 4 个附件：
1. DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk：完整离线版安装包（versionCode 42，共 1,654,088,942 字节，已通过 v2 和 v3 签名及 zipalign 校验）。
2. DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk.sha256：安装包对应的 SHA256 校验文件。
3. DroidDeck-USB-Stream-Setup-r07.zip：Windows 电脑端零第三方软件 USB 有线优先串流自动脚本与使用说明。
4. DroidDeck-r07-Source-and-Audit.zip：libx264 桥接汇编源码、build_r07.py 构建脚本与校验摘要 r07-audit.json。

安装包 SHA256 校验值：
f7263598ae336ad106721cd6de3e3d31e62c7de6510c312e07655be3bb8b89f3

Windows PowerShell 校验命令：
Get-FileHash .\DroidDeck-Dimensity-Full-0.5.10-r07-offline.apk -Algorithm SHA256


四、安装与使用说明

1. 手机端安装
直接安装本 APK 即可；如果手机里已有同签名的官方天玑离线版 DroidDeck，支持原地覆盖安装，原有登录态、设置与游戏数据会保留。使用原生 Steam 远程畅玩时，请勿同时关闭手机 Wi-Fi 和移动数据，因为 Steam 需要双方维持账号在线。

2. 电脑端 USB 有线优先串流（可选）
（1）解压 DroidDeck-USB-Stream-Setup-r07.zip。
（2）双击运行 Setup-USB-Stream-Metric.bat，在系统授权弹窗中点击“是”。
（3）手机连接数据线并开启 USB 网络共享，保持 Wi-Fi 开启、移动数据关闭。
（4）电脑端 Steam 识别到手机后直接点击“流式传输”，即可自动走低于 1 ms 的 USB 直连；拔线后会自动恢复普通 Wi-Fi 串流。
（5）如需卸载规则并恢复默认设置，双击 Uninstall-USB-Stream-Metric.bat 即可。

3. 性能与日常建议
（1）在小米“手机管家，游戏加速”中手动添加 DroidDeck 并开启性能模式。
（2）长期插电脑有线游玩时，建议保持电量在 20% 以上（或搭配带 PD 快充口的 Type-C 扩展坞），避免低电量锁频导致编码和游戏掉帧。
（3）高负载 3D 游戏建议配合散热背夹将机身温度控制在 45 摄氏度以内。


五、声明与免责说明

1. 来源与版权：本仓库为个人基于 DroidDeck 官方天玑离线版进行的兼容性优化、功能增强与二次打包存档。上游项目及内置开源组件（包括 gamescope、PipeWire、x264、DXVK、Proton、Wine、FEX 等）的版权归原作者及对应开源许可协议所有。
2. 用途限制：本项目仅供个人学习、技术研究与同机型玩家交流使用，不包含也不提供任何商业游戏本体、账号、破解内容或规避网络及版权保护机制的组件。请支持正版游戏并遵守所在地区法律法规与软件许可协议。
3. 风险提示：修改版安装包按现状提供，不作任何明示或暗示的担保。安装前请自行备份重要存档与数据，因使用本软件产生的任何设备异常、数据损失或账号问题由使用者自行承担。
