# CMP 170 HX：PCIe Gen3 能力锁研究

> 这是中文 Wiki 草稿。项目默认使用英文记录，中文页面用于帮助社区快速理解当前结论。
> 本项目是研究与同行审阅邀请，不是可直接运行的“解锁工具”。

## 当前结论

实验卡稳定运行在 **PCIe Gen2 x16**。我们可以让根端口接受 Gen3 target，也可以写入相关 GPU XP policy 并反复发出 CHANGE_SPEED，但实际链路仍回到 Gen2。

目前最强的能力判定模型是：

    Gen3Supported = !0x00820250[0] && 0x00088610[12]

实卡读回：

| 项目 | 数值 | 解释 |
|---|---:|---|
| <code>0x00820250[0]</code> | <code>1</code> | Gen3 禁用熔丝选项已置位 |
| <code>0x00088610[12]</code> | <code>1</code> | hierarchy 层允许 Gen3 |
| CAP2 | <code>0x06</code> | 只公布 Gen1+Gen2 |
| VSEC DEVICE bit12 | <code>0</code> | 只读 Gen3 capability 未置位 |

所以能力条件为假。真正的 blocker 位于普通 retrain 之前。

~~~mermaid
flowchart TD
    A[熔丝 / OTP sense] --> B{Gen3 禁用项 = 1}
    C[hierarchy Gen3 = 1] --> D{Gen3Supported}
    B --> D
    D -->|false| E[CAP2 / VSEC 不公布 Gen3]
    E --> F[驱动仍可请求 retrain]
    F --> G[最终 Gen2 x16]
~~~

## 实验做到了哪里

| 阶段 | 结果 |
|---|---|
| v1 | 写入前安全拒绝，发现 remote-rate 会在训练后重新锁存 |
| v2 | XVE target-speed 写入不锁存，没有执行物理 retrain |
| v3 | 根端口和 XP policy 写入成功，一次 retrain 后仍为 Gen2 x16 |
| v4 revised4 | 501 次有界尝试全部完成，最终仍为 Gen2 x16 |
| 源码/二进制对齐 | 定位精确 fuse + hierarchy 支持条件 |

v4 没有出现宽度下降、持续 training、fatal AER、Xid 或掉卡。它证明“多 retrain 几次”不是缺失的机制。

## 后续负结果：逻辑 Gen3 不等于物理 Gen3

后续一次受控实验曾让逻辑请求路径进入 Gen3 请求状态并到达官方的物理
transition 路径，但端点的 capability/target 读回仍是 Gen2，最终链路仍是
Gen2 x16。两秒内对 root/endpoint 进行 463,712 次配对采样，全部都是
Gen2 x16；可见 root training 脉冲与端点 Recovery 活动，但未观察到端点
Training、Equalization 或 8.0 GT/s。

仅设置 root target 或 root 的 equalization 控制也没有改变结果。这进一步
支持“端点 capability/target plane 或更早的 publisher/latch 才是 blocker”
的模型，而不是 root policy、retrain 次数或 retimer 参数本身。

该结果是脱敏的负结果总结：不含实现、二进制、固件、寄存器写入序列、机器
身份或原始日志；不能作为解锁教程。请阅读英文
[follow-up negative results](../docs/FOLLOW_UP_NEGATIVE_RESULTS.md) 的证据边界。

## 为什么不能直接改显示值

PCIe Gen3 需要：

1. 端点能力层承认 Gen3；
2. 两端政策目标是 Gen3；
3. LTSSM/equalization 真正完成 8.0 GT/s 训练。

修改 Link Status、CAP2 或驱动输出最多只能伪造第 1 层的显示，不能产生物理速率，还会破坏证据。因此我们不会将“显示 Gen3”当成成功。

## 当前 blocker

公开研究描述过 soft-fuse/IFF 方向，但实卡的只读状态阻止软件覆盖。现有 XVE override 不覆盖 <code>0x00820250[0]</code> 的 Gen3 禁用项；已检查的 HULK 是 ECC 权限证书；所谓 VBIOS “5 个 Gen3 字节”也没有得到控制流支持。

最后一条仍连贯的软件假设，是在 authenticated protected GSP code 内绕过 fuse-policy 拒绝，再观察 CAP2/VSEC 是否真的改变。但目前只定位了候选指令，尚未证明能可靠写入受保护代码区域。

## 已证明与未证明

**已证明：**

- Gen2 x16 稳定；
- 根端口 Gen3 target 可锁存；
- XP policy 和 CHANGE_SPEED 路径可工作；
- 501 次 retrain 不会自动越过能力门；
- 实卡 fuse disable 位为 1；
- authenticated security-coprocessor path 能运行、能读普通 sysmem、能读目标 protected-code word。

**未证明：**

- 可逆清除/覆盖 fuse disable；
- 受保护代码区域四字节写入成功；
- CAP2 从 0x06 变为 0x0e；
- VSEC DEVICE Gen3 bit 变为 1；
- 物理 8.0 GT/s；
- 可以长期稳定使用的 Gen3。

## 社区需要什么

最有价值的资料：

1. GA100 fuse XML、raw-row、BootROM/XVE 初始化或 reset-domain 资料；
2. GA100 SEC2 FBIF/WPR/subWPR/PLM 与 DMA completion/error 文档；
3. 精确 CMP 170 HX 板版 schematic/MCU firmware/API；
4. 平台 retimer/redriver 型号与数据手册；
5. 同卡、同槽位、不同平台的只读对比；
6. 工厂 PCIe eye/equalization 记录。

提交发现时请带上硬件身份、来源、读取阶段、复位边界、原始输出和 SHA-256。其他 GPU 上的一个寄存器值可以作为线索，但不能直接证明 CMP 170 HX 的机制。

## 安全边界

- 不提交专有源码、固件、VBIOS、密钥、license 或凭据；
- 不提交 OTP/fuse/VBIOS mutation 教程；
- 不把 status spoof 当成物理成功；
- 不根据本 Wiki 直接重跑硬件实验；
- 所有未来实验都需要单独的一次性审核、恢复方案和授权。

更多内容：

- [English README](../README.md)
- [证据与 claim 边界](../docs/EVIDENCE.md)
- [研究路线图](../docs/ROADMAP.md)
- [公开资料与 Credits](../docs/REFERENCES.md)
- [如何贡献](../CONTRIBUTING.md)
- [安全与发布边界](../SAFETY.md)
