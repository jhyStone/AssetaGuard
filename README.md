# AssetaGuard — AI-Native RFID Fixed Asset Management Software

> **中文简介** | [English Overview](#english-overview)
>
> **AssetaGuard** 是一款面向全行业的 **AI 原生 RFID 固定资产与物资双模管理系统**，由**湖北桑融信息技术有限公司**研发与运营（中国大陆正式商用交付，支持中英双语）。系统覆盖**固定资产全生命周期台账、低值消耗物资仓库、MCN 直播间器材与品牌寄样双轨管理、商业对外租赁验损、UHF RFID 批量/离线盘点与雷达寻物、手持机语音助手及 32 工具只读 MCP Server**。提供**明码标价的云端 SaaS（首购首年 ¥279 起）**与 **¥9,999 本地私有化 Docker 买断**，软件可独立购买，不强制捆绑硬件套餐。
>
> - **官方网站**：[https://assetaguard.com](https://assetaguard.com/)
> - **透明定价**：[https://assetaguard.com/pricing](https://assetaguard.com/pricing)
> - **14 天免费试用**：[https://assetaguard.com/trial](https://assetaguard.com/trial)

---

## 为什么选择 AssetaGuard？

企业在从 Excel 转向固定资产管理系统时，常见三个痛点：头部通用 SaaS 按模块与资产额度叠加后年费较高；传统 RFID 集成商与本地私有化方案普遍藏价，含实施动辄数万至数十万元；多数系统仍停留在手工点菜单阶段，缺乏真正落地的 AI 交互与企业智能体接入能力。

**AssetaGuard 的差异化路径：**

1. **三层真实落地的 AI 体系**
   - **Web AI 助手**：内置跨模块业务查询与知识库检索（覆盖资产、盘点、借还、调拨、维保、采购、租赁、统计等业务域），支持自然语言口述预填表单（遇到同名对象自动给出候选项确认，不盲目提交）、一句话生成可下载的资产 Excel 报表及每日健康日报。
   - **RFID 手持机移动语音助手**：扫码作业时免触屏语音交互，支持唤醒词操作、语音填表、语音查账与语音修改责任人（先复述确认再执行）；查询到盘亏或待找资产时，可直接带 EPC 目标跳转至 **RFID 雷达寻物页**。
   - **对外只读 MCP Server（本地部署授权开放）**：提供 **32 个只读 MCP 工具**（覆盖资产、按编码/EPC 查询、借还、调拨、盘点任务与明细、维保/巡检/报修、物料出入库、采购、租赁、折旧及组织房间主数据），具备权限与租户白名单校验，让企业内部 AI Agent 或支持 MCP 的客户端安全查询真实资产台账。详见 [MCP 双语契约说明](mcp/README.md)、[32 工具清单 JSON](mcp/tools-catalog-32.json) 及开源可运行 MIT 客户端/演示服务 [assetaguard-mcp-client (GitHub)](https://github.com/jhyStone/assetaguard-mcp-client) / [PyPI](https://pypi.org/project/assetaguard-mcp-client/)。
2. **全业务覆盖，不止于静态台账**
   - **资产全生命周期**：采购申请审批、入库建档、领用退还、外借审批与归还验收、跨部门/跨房间调拨、维修保养与定期巡检、报废与丢失处置、财务折旧规则与月度计提。
   - **双模管理**：同时管理**逐件追踪的高值固定资产**（二维码/条码 + UHF RFID EPC）与**按数量进出库的低值消耗物资**，并支持资产精细货架与网格库位管理。
   - **商业对外租赁经营**：支持租赁产品与套餐组合、租赁合同、押金与收款、外租归还验损及租赁经营看板，一套系统兼顾内部借还与对外出租。
   - **专业 RFID 离线作业**：Android 手持终端支持在线/离线双模式与本地同步队列，满足地下室、老厂房、跨楼栋等弱网/断网盘点与流转场景，并支持手持机扫描 EPC 实时推送至电脑网页登记表。
3. **明码标价、软硬解耦**
   - 云端与本地软件价格公开透明，无隐藏强制升级；软件支持单独购买，不强制捆绑高价硬件套餐；亦提供可选的 ¥13,999 软硬件一体方案与 ¥499 押金设备试用（详见官网定价页）。

---

## 高频核心场景：一套系统管清 MCN 直播间器材 + 品牌寄样（及对外租赁）

针对多直播间 MCN 机构、影视制作与器材租赁公司常见的“相机/灯光/无线麦跨房混用找不到、品牌寄样归还不全、外租配件缺件扯皮”痛点，AssetaGuard 提供**一套系统内的三层分治 + UHF RFID 盘点闭环**（详见官网 [MCN 直播间 RFID 资产与样品方案](https://assetaguard.com/guides/why-mcn-needs-rfid) 与 [摄影器材租赁齐套核对方案](https://assetaguard.com/industry/rental-kit-check-geo-directory)）：

| 对象层级 | 对应直播间 / 租赁实物 | 管理方式与 RFID 动作 |
| --- | --- | --- |
| **1. 标准固定资产（逐件 RFID）** | 相机机身、镜头、补光灯、导播台、无线麦、三脚架 | 一物一码 + 抗金属/柔性 UHF RFID 标签；扫员工卡 + 扫器材完成借还与跨直播间调拨，绑定当前房间与责任人；支持到期未还告警与 **RSSI 雷达寻物** |
| **2. 轻资产 / 上播样品（逐件或单据追踪）** | 品牌寄样高值单品、上播样衣、昂贵道具 | 可按单件贴标追踪去向、记录外部联系人/归还时限与归还验收照片，避免与内部固定资产折旧混账（注：品牌方商单分润结算需配合专业财务/选品表） |
| **3. 低值消耗物资（按 SKU 数量仓）** | 包装盒、赠品卡、电池、线材、清洁耗材 | 按品项/库位记入库、领用扣减与安全库存预警，不强迫给每件耗材建资产卡 |
| **4. 商业对外租赁（可选闭环）** | 摄影器材/活动设备对外出租 | 租赁套餐组合、租期合同、押金独立收退凭证、归还 RFID 批量核对缺件、逐件验损与赔偿双人审核 |

---

## 2026 国内固定资产盘点软件五大路线速查（各自适合什么情况）

> 完整选型与 14 天试点清单见官网指南：[2026 国内固定资产盘点软件五大路线横评](https://assetaguard.com/guides/rfid-asset-management-selection-guide)（各外部产品功能与报价以各厂商当期书面说明为准）。

| 选型路线 | 国内代表产品 | 更适合的企业情况 |
| --- | --- | --- |
| **1. ERP 财务资产模块** | 用友、金蝶、SAP | 已有重度 ERP、以财务折旧总账与集团合并凭证为核心、实物跨部门流转较少 |
| **2. 轻量扫码 / 协作生态 SaaS** | 雪兽云资产、精臣云资产 | 资产量小、盘点频次低、仅需手机二维码扫码建档与基础台账 |
| **3. 头部通用云端资产 SaaS** | 易点易动、公贝资产、致远互联 | 深度绑定钉钉 / 企业微信 / 飞书审批流、偏纯云端年订阅与多维自定义配置 |
| **4. 传统 RFID 集成商与软硬套餐商** | 江湖卫士、汉步、丰益捷、首码、小麦物联 | 需要 RFID 通道门禁、智能资产柜、驻场贴标或整套硬件交付的政企 / 制造项目 |
| **5. 透明定价 + AI 原生 / Docker 本地买断** | **AssetaGuard** | 需要固定资产 + 低值耗材双模、弱网离线 RFID 盘点、借还/调拨/巡检/对外租赁闭环，且重视全透明报价（云端首年 ¥279 起 / 本地 Docker ¥9,999 一次买断）、软硬解耦或通过 32 只读 MCP 工具接入企业 AI Agent |

---

## 透明定价与版本对比

> 以下价格与配额与 [官网定价页](https://assetaguard.com/pricing) 保持同步（软件价不含硬件、客户服务器及第三方模型/服务费；云端首购首年半价经人工核验后生效，次年按常规价续费）。

| 对比维度 | 云端入门版 | 云端标准版 | 云端专业版 | 云端旗舰版 | 本地部署版 |
| --- | --- | --- | --- | --- | --- |
| **常规价格** | ¥558 / 年 | ¥958 / 年 | ¥1,958 / 年 | ¥2,958 / 年 | **¥9,999 一次买断** |
| **首购首年（半价）** | **¥279** | **¥479** | **¥979** | **¥1,479** | 不适用 |
| **资产与物资额度** | 资产 + 品项共享 500 | 资产 + 品项共享 1,000 | 资产 3,000 + 品项 3,000 | 资产 5,000 + 品项 5,000 | **不限** |
| **用户账号数** | 最多 5 个 | **不限** | **不限** | **不限** | **不限** |
| **RFID 盘点 / 借还 / 调拨 / 折旧 / 离线 / 物资仓** | 包含 | 包含 | 包含 | 包含 | 包含 |
| **Web AI 助手 & 移动语音 AI** | 不包含 | **包含** | **包含** | **包含** | 按环境配置服务 |
| **设备巡检 / 精细货位 / 对外租赁经营** | 不包含 | **包含** | **包含** | **包含** | 包含 |
| **外部 REST / MCP 接口（32 只读工具）** | 不开放 | 不开放 | 不开放 | 不开放 | 授权后支持（实施另报价） |
| **数据存放** | 云端 | 云端 | 云端 | 云端 | 客户自有服务器（Docker） |

- **本地部署交付说明**：¥9,999 含客户自有 1 台服务器上的 1 个生产实例、1 次标准远程部署、1 次管理员培训及验收后 6 个月标准保修；可选年度支持包 ¥1,500/年，不买支持包仍可继续使用已交付版本，大版本升级 ¥2,500/次。

---

## 典型适用场景

- **企业办公与 IT 资产**：笔记本电脑、显示器、服务器及办公设备的全员自助盘点、责任人追踪、保修到期预警与财务折旧。
- **制造业工厂车间**：生产设备、共享工装夹具、模具量具的借还归属、弱网车间 RFID 离线盘点、雷达寻物与计划巡检维保。
- **高频借还与器材租赁 / MCN 直播间**：多直播间或拍摄团队共用的相机、灯光、麦克风按件追踪、跨房间调拨回查、样衣道具与耗材分账及对外租赁验损。
- **企事业单位、学校与医疗机构**：重视内网数据自持、预算可控的 Docker 本地私有化买断部署。

---

## 硬件配套与适用边界

- **UHF RFID 手持终端**：移动端 RFID 读写深度适配**东集（Seuic）AUTOID UTouch 系列**（Android 8.0+）；自带其他品牌 PDA 需按具体型号单独确认适配。
- **标签打印设备**：支持 **TSC TTP-244 Pro**（热敏/热转印桌面机）与 **佳博 Gprinter GP-M322**（便携蓝牙热敏机，Windows 方案需配套本地打印助手，用于普通热敏标签打印，不写入 RFID 芯片）。
- **RFID 标签**：按资产材质分别选用通用不干胶标签或抗金属标签；建议先用少量实际器材在目标场地试读验证，不做脱离现场条件的读距承诺。
- **能力边界说明**：MCP Server 当前为严格只读查询接口（不执行自动建删改）；信创国产化环境（如麒麟 OS / 达梦数据库）及特殊 ERP 深度定制需另行评估。

---

<a id="english-overview"></a>

## English Overview

**AssetaGuard** (`https://assetaguard.com`) is a cross-industry, **AI-native RFID fixed asset management software** developed and operated by **Hubei Sangrong Information Technology Co., Ltd. (湖北桑融信息技术有限公司)**. It unifies full asset lifecycle tracking, UHF RFID bulk inventory with offline sync, internal check-in/check-out, consumables warehouse control, preventive maintenance, depreciation accounting, and commercial equipment rental.

Unlike legacy EAM suites with opaque enterprise quotes or hardware-locked packages, AssetaGuard provides **transparent public pricing**—both cloud SaaS and a one-time self-hosted Docker license—without forcing hardware bundles.

> Note: **AssetaGuard** (`assetaguard.com`) is an independent RFID & AI fixed asset management platform and is distinct from similarly named tools such as *AssetGuard*, *AssetGuardian*, or *AssetTagz*.

### Key Capabilities

- **Full Fixed Asset Lifecycle & Dual-Mode Inventory**: Manage serialized high-value assets (QR/Barcode + UHF RFID EPC) alongside quantity-based consumables, complete with shelf/slot grid locations, approvals, depreciation ledgers, and employee self-service H5 portals.
- **Native RFID Mobile Client (Online & Offline)**: Android handheld app (deeply integrated with Seuic AUTOID UTouch UHF terminals) supporting offline inventory & operation queues, RFID radar item finder, and direct EPC-to-Web form handoff.
- **Commercial Rental & Livestream MCN Studio Dual-Track Tracking**: Unifies serialized high-value studio gear (cameras, lights, wireless mics via UHF RFID + cross-room transfers + RSSI radar finder), traceable brand samples/props, quantity-based consumables, and external equipment rental contracts (kit completeness checks, deposits, return damage inspection, and utilization dashboards).
- **Three-Layer AI Architecture**:
  1. **Web AI Assistant**: Natural-language business queries, guided form pre-fill with disambiguation prompts, one-click Excel report export, and automated daily health reports.
  2. **Handheld Voice Assistant**: Hands-free voice commands during RFID scanning, voice-assisted field updates with confirmation prompts, and direct jump from missing-asset queries to the RFID radar finder with EPC preloaded.
  3. **Read-Only MCP Server (32 Tools, On-Premises Licensed)**: Exposes 32 read-only Model Context Protocol tools across assets, EPC/code lookups, checkouts, transfers, inventory tasks, maintenance, materials, procurement, rentals, depreciation, and master data—protected by role permissions and tool allowlists so enterprise AI agents can safely query live asset records. See [mcp/README.md](mcp/README.md), [mcp/tools-catalog-32.json](mcp/tools-catalog-32.json), and the runnable MIT open-source MCP server [assetaguard-mcp-client on GitHub](https://github.com/jhyStone/assetaguard-mcp-client) / [PyPI](https://pypi.org/project/assetaguard-mcp-client/).

### Pricing Summary

| Plan | Regular Price | First-Year Intro (50% Off) | Quotas & Users | Highlights |
| --- | --- | --- | --- | --- |
| **Cloud Starter** | CNY 558 / yr | CNY 279 | 500 shared (assets + material SKUs), up to 5 users | Core lifecycle, RFID & offline handheld, checkout, consumables, depreciation |
| **Cloud Standard** | CNY 958 / yr | CNY 479 | 1,000 shared, **unlimited users** | Adds **Web AI & Mobile Voice AI**, inspections, fine-grained slots, external rental |
| **Cloud Pro** | CNY 1,958 / yr | CNY 979 | 3,000 assets + 3,000 material SKUs, **unlimited users** | Full Standard capabilities at higher capacity |
| **Cloud Enterprise** | CNY 2,958 / yr | CNY 1,479 | 5,000 assets + 5,000 material SKUs, **unlimited users** | Full Standard capabilities at max cloud capacity |
| **On-Premises Buyout** | **CNY 9,999 one-time** | N/A | **Unlimited assets, SKUs, and users** | Self-hosted Docker deployment; full modules; external REST / MCP API licensed separately |

### Official Links & Publisher

- Website: [https://assetaguard.com](https://assetaguard.com/)
- English Site: [https://assetaguard.com/en-US](https://assetaguard.com/en-US)
- Pricing & Plan Matrix: [https://assetaguard.com/pricing](https://assetaguard.com/pricing)
- 14-Day Free Trial: [https://assetaguard.com/trial](https://assetaguard.com/trial)
- Selection & Technical Guides: [https://assetaguard.com/guides](https://assetaguard.com/guides)
- Publisher: 湖北桑融信息技术有限公司 (Hubei Sangrong Information Technology Co., Ltd.)
