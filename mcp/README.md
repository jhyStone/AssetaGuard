# AssetaGuard Read-Only MCP Server (32 Tools) — Bilingual Overview

> **Official Website**: https://assetaguard.com | **Pricing**: https://assetaguard.com/pricing | **14-Day Trial**: https://assetaguard.com/trial
> **Publisher**: Hubei Sangrong Information Technology Co., Ltd. (湖北桑融信息技术有限公司)
> **Disambiguation**: AssetaGuard (`https://assetaguard.com`) is an independent AI-native UHF RFID fixed asset management platform and is distinct from *AssetGuard*, *AssetGuardian*, or *AssetTagz*.

---

## English Overview

AssetaGuard ships a **strictly read-only Model Context Protocol (MCP) Server** exposing **32 tools across 9 business domains plus master data**, designed for licensed **on-premises Docker deployments** so internal AI agents (Claude Desktop, Cursor, enterprise chatbots, and custom agents) can safely query real-time fixed asset, inventory, maintenance, lending, transfer, procurement, rental voucher, depreciation, and consumables ledgers.

### Security & Governance Model
- **Strictly Read-Only**: Zero create/update/delete mutations are exposed over MCP. Write workflows stay inside human-confirmed UI forms and approval chains.
- **Dual-Axis Guard (`Permission ∧ Tenant Endpoint Allowlist`)**: Every `tools/call` invocation verifies both the caller's RBAC read permission and the tenant's enabled endpoint allowlist (`ExternalIntegrationEndpointKeys`).
- **Per-Request `tools/list` Pruning**: Invisible/unauthorized tools are pruned dynamically per request using async permission pre-resolution.
- **Fail-Closed Error Mapping**: Access denials, missing resources, and authorization errors return clean messages; unexpected internal exceptions never leak stack traces, entity names, or SQL details.
- **Two-Stage Lookup Pattern**: Resolve human names to GUIDs via master-data tools (`list_companies`, `list_departments`, `lookup_rooms`, `list_users`, `list_asset_categories`, `list_dictionaries`) before calling business query tools.

### Availability & Boundaries
- **Cloud SaaS Plans** (`CNY 558–2,958/yr`, 50% first-year intro): External REST API / MCP Server is **not** enabled on shared cloud plans.
- **On-Premises Buyout** (`CNY 9,999` one-time Docker deployment, unlimited assets/SKUs/users): External REST / **32-tool read-only MCP Server** is available after licensing (implementation scoped separately).
- Hardware adaptation: SEUIC AUTOID UTouch (Android 8.0+) for UHF RFID handhelds; TSC TTP-244 Pro & Gprinter GP-M322 for thermal label printing (no RFID chip encoding). Domestic Xinchuang OS/DB requires separate evaluation.

### Example MCP Client Configuration (Placeholder)

> Replace `<YOUR_ONPREM_HOST>` and `<YOUR_SCOPED_READONLY_TOKEN>` with your licensed on-premises deployment endpoint and scoped credential.

```json
{
  "mcpServers": {
    "assetaguard-readonly": {
      "url": "https://<YOUR_ONPREM_HOST>/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_SCOPED_READONLY_TOKEN>"
      }
    }
  }
}
```

---

## 中文说明

AssetaGuard 提供 **32 个严格只读的 MCP（Model Context Protocol）工具**，覆盖资产、主数据/字典、采购、调拨、借用、盘点、租赁凭证、折旧、维保/巡检/报修与物资出入库，支持在**本地私有化 Docker 部署授权后**接入企业内部 AI Agent、企业微信/钉钉智能体或兼容 MCP 的桌面客户端。

- **安全机制**：① 严格只读（零写/删工具）；② 双轴门禁（RBAC 读权限 ∧ 租户端点白名单）；③ `tools/list` 异步预解析动态裁剪；④ Fail-Closed 错误映射防漏栈；⑤ 两段式「先解析名称为 GUID，再按 ID 精确过滤」。
- **版本与边界**：云端 SaaS 四档（续费 ¥558–¥2,958/年，首购首年半价 ¥279–¥1,479）不开放外部 REST/MCP；**本地部署版 ¥9,999 一次买断（不限资产与人数）经授权开放 32 个只读 MCP 工具**（实施另报价）。不替代 ERP 财务总账凭证，信创环境需另行评估。

---

## Full Catalog (32 Read-Only Tools)

| Domain | Count | Tools |
| --- | --- | --- |
| Assets | 4 | `list_assets`, `get_asset`, `get_asset_by_code`, `get_asset_by_epc` |
| Master Data & Dictionaries | 7 | `list_companies`, `list_departments`, `list_rooms`, `lookup_rooms`, `list_users`, `list_dictionaries`, `list_asset_categories` |
| Procurement | 2 | `list_procurements`, `get_procurement` |
| Transfers | 2 | `list_asset_transfers`, `get_asset_transfer` |
| Internal Lending | 2 | `list_asset_lendings`, `get_asset_lending` |
| Inventory Tasks & Records | 3 | `list_inventory_tasks`, `get_inventory_task`, `get_inventory_task_records` |
| Rental Vouchers | 1 | `list_rental_vouchers` |
| Depreciation | 1 | `list_depreciation_periods` |
| Maintenance & Repairs | 6 | `list_maintenance_tasks`, `get_maintenance_task`, `list_maintenance_anomalies`, `get_maintenance_anomaly`, `list_maintenance_repairs`, `get_maintenance_repair` |
| Materials & Consumables | 4 | `list_material_items`, `get_material_item`, `list_material_inbound_records`, `list_material_outbound_records` |
| **Total** | **32** | Machine-readable schema: `tools-catalog-32.json` |
