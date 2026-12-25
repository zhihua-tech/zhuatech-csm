# 客户成功管理系统 / ZhuaTech CSM


## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、A组存量收入元、A组健康分、B组存量收入元、B组健康分、最低加权健康分、低健康判定分。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 收入加权客户健康度 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对收入加权健康分、低健康收入元、低健康收入占比%。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：收入加权客户健康度

以两组存量收入作为权重计算健康分，并突出低健康收入敞口，避免简单平均掩盖大客户风险；不是流失概率预测。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 2026-10-23 功能更新：存量收入留存桥接分析

区分存量扩张、降购、流失和新增收入，计算NRR与GRR，避免把新增客户收入混入存量留存分子。

登录真实后端后，点击右下角“业务计算工具”，可输入结构化数据、执行计算和导出完整结果。该功能已实现后端算法，并非静态示例响应。

接口：`POST /api/workbench/revenue-retention-bridge`（沿用当前登录 JWT）。计算仅处理本次输入，不读取其他用户记录，不写入业务单据、不自动审批、不调用外部模型。算法口径、输入示例、边界和测试方法见[本次更新说明](docs/AI_WORKFLOW_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

> Customer Success Management community source project by ZhuaTech

[![Java 21](https://img.shields.io/badge/Java-21-2f6f75)](backend/pom.xml) [![Vue 3](https://img.shields.io/badge/Vue-3-42b883)](frontend/package.json) [![MySQL 8](https://img.shields.io/badge/MySQL-8-4479a1)](compose.yaml) [![个人非商用](https://img.shields.io/badge/license-personal%20non--commercial-b47b3a)](LICENSE)

## 项目说明

上海如静知华信息科技有限公司以真实企业岗位分工为背景构建了这套 CSM 社区源码版：围绕客户目标、健康度、风险和续约，把交付后的价值经营变成持续动作。 更多企业数字化方案请访问[知华科技官网](https://www.zhuatech.cn/)。

| 核心流程 | 使用角色 |
| --- | --- |
| 客户接入 → 目标共识 → 成功计划 → 健康监测 → 风险干预 → 续约复盘 | 客户成功经理、CSM 负责人、风险评审人、系统管理员 |

## 页面与交互

### 客户成功运营驾驶舱

![客户成功运营驾驶舱](docs/images/csm-success-dashboard.png)

### 成功计划与风险台账

![成功计划与风险台账](docs/images/csm-plan-register.png)

### 客户成功经理工作台

![客户成功经理工作台](docs/images/csm-manager-workbench.png)

截图由仓库中的 Vue 应用实际运行后生成，展示的业务数据均为虚构演示数据。

## 能力清单

1. 客户组合、成功计划与里程碑
2. 健康信号、风险评审和干预任务
3. 触点记录、价值实现与续约预测

## 技术方案

| 部分 | 技术与职责 |
| --- | --- |
| 后端 | Java 21、Spring Boot、Spring Security、JPA、Flyway |
| 前端 | Vue 3、Pinia、Vue Router、Axios、Vite，响应式管理端与 H5 岗位端 |
| 数据 | MySQL 8；H2 集成测试 |
| 交付 | Docker Compose、Nginx、环境变量配置 |

Java 工程包名为 `cn.zhuatech.csm`，数据库名为 `zhuatech_csm`。角色覆盖客户成功经理、CSM 负责人、风险评审人、系统管理员。

## 开始运行

仅看演示界面：

```bash
cd frontend
npm install
npm run dev:demo
```

打开 `http://localhost:5173`。管理端账号 `planner / Demo@2026`，岗位端账号 `operator / Demo@2026`。

完整启动：

```bash
cp .env.example .env
# 修改数据库密码与 JWT_SECRET
docker compose up --build
```

## 安全提醒

仓库中的账号、客户、指标、工单和经营数据均为虚构演示数据。正式落地时应更换默认密码与 JWT 密钥，配置 HTTPS、最小权限、数据库备份、操作审计、脱敏策略，并按照所在行业完成安全与合规评估。

## 授权方式

本工程仅允许个人、非商业性的学习、研究和技术交流，**不得商用**。企业内部使用、生产部署、SaaS、客户交付、收费培训、咨询实施及品牌替换，均须事先取得上海如静知华信息科技有限公司书面授权。完整条款见 [LICENSE](LICENSE)。

需要深度开发、私有化部署、系统集成或商业授权，请访问[知华科技官网](https://www.zhuatech.cn/)，也可扫码添加微信咨询：

| 微信咨询 1 | 微信咨询 2 |
| --- | --- |
| ![知华科技微信咨询二维码 1](docs/images/zhuatech-wechat-consulting.png) | ![知华科技微信咨询二维码 2](docs/images/zhuatech-wechat-consulting-2.png) |

关键词：CSM 源码、客户成功系统、客户健康度、续约管理、Java CSM、Vue CSM、知华科技、上海如静知华信息科技有限公司。

## 客户续费准备度

`POST /api/admin/renewal-readiness` 将产品采用、客户健康、未解决工单、高层关系和增购机会转成续费准备分。风险客户会进入升级队列，并获得采用提升、问题清零与高层关系建设建议。

## 客户健康预警

新增 `POST /api/csm/insights/customer-health`，结合使用趋势、关键工单、功能采用、NPS、高层关系和逾期款项生成健康分，输出 `HEALTHY`、`AT_RISK` 或 `CRITICAL`。

## 企业级客户升级事件治理

新增 `POST /api/enterprise/csm/customer-escalation-governance`，统一检查责任体系、客户沟通、事件遏制、恢复 SLA、根因和恢复计划，返回 `PROCEED / EXECUTIVE_REVIEW / BLOCKED`。详见 [客户升级治理说明](docs/ENTERPRISE_CUSTOMER_ESCALATION.md)。
