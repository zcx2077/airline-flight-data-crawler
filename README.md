# 航空航司爬虫 / 航司数据采集（Airline Flight Data Crawler）

> 航空航司公开页面与授权数据源采集：航班时刻、航班动态、运价、舱位、税费、退改签 / 行李规则；支持静态页、动态渲染页、公开 API / JSON、文件定时同步，清洗输出 Excel / CSV / API / 看板。

**关键词 / Keywords**：`航空航司爬虫` · `航司爬虫` · `航班数据` · `航班动态` · `航班时刻` · `运价` · `舱位` · `退改签规则` · `机票数据` · `airline crawler` · `flight crawler` · `flight data` · `web scraping` · `Python` · `Playwright` · `Requests` · `pandas` · `SQLite` · `NDC` · `GDS`

## 如果你正在遇到这些问题

- 航司官网的航班列表和详情字段不统一，机场三字码、时间、舱位映射混乱
- 页面是动态渲染的，直接 `requests` 拿不到数据，需要滚动、点击展开、监听接口
- 运价、舱位、税费、退改签规则分散在多个接口或文件里，拼不起来
- 分页、时区、跨天航班、共享航班、经停航段处理起来很乱
- 需要定时全量 / 增量同步、失败重试、日志和对账
- 航司国际站有 Imperva reese84 / Akamai / Cloudflare 等反爬，公开页面采集不稳定
- 数据最终要交付成 Excel / CSV / API / 看板，字段固定、能验收

## 做了什么

### 数据范围

- **航班时刻 / 动态**：航班号、航司、出发 / 到达机场、计划 / 实际时间、延误、取消、状态
- **运价 / 舱位 / 税费**：航线、舱位、价格、税费、币种、有效期
- **退改签 / 行李规则**：退票、改期、行李额、规则说明
- **航线 / 机场**：通航点、机场信息、中转 / 经停 / 共享航班
- **授权分销 / 对账文件**：票代 / 航司合作方文件、字段转换

### 采集方式

- **静态页 / 列表 / 详情**：分页抓取、字段抽取、链接补全、编码处理
- **动态渲染页**：Playwright 渲染、等待、滚动、点击展开，捕获网络响应
- **公开 API / JSON**：请求分析、分页参数、字段映射、错误码处理
- **文件 / 定时同步**：CSV / Excel / SFTP、全量 / 增量、失败重试、日志、对账
- **国际站反爬适配**：处理过 Imperva reese84、Akamai Bot Manager、Cloudflare 等不同形态下的公开航司数据采集，配合纯协议 / 补环境思路（细节见下方相关专题）

### 清洗与交付

- 字段标准化：机场三字码、航司代码、时间与币种统一、舱位映射、共享 / 经停航段展开
- 数据质量：去重、空值 / 异常标记、时区统一、同步延迟与对账统计
- 输出形式：Excel / CSV、JSON API、SQLite、看板 / 告警
- 工程化：Windows / Linux 部署、配置文件、日志、使用说明、定时任务

## 已做案例（脱敏）

- 多家航司国际站的航班查询 / 运价数据采集与字段整理，覆盖 Imperva reese84、Akamai Bot Manager、Cloudflare 等不同反爬形态
- 航班时刻、动态、舱位、退改签 / 行李规则的结构化整理与导出
- 公开页面、公开 API / JSON、合作方文件等多种数据源的统一清洗与定时同步
- 输出 Excel / CSV / API / 看板，字段固定、可复查、可对账

## 合规边界

- 只做**公开页面**或**已获得授权 / 合作证明**的数据源；遵守目标站点条款、robots 与授权范围
- 不做：登录后 / 会员 / 付费墙数据、验证码暴力破解、批量账号、非公开运价、旅客个人信息
- 控制请求频率，不绕过授权边界；涉及风控差异时只做公开数据可访问性研究

> 这里只记录思路与指标，不公开核心实现代码、密钥、目标站点域名和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub 即可）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：航司数据字段设计、动态页 / API 采集、清洗与定时同步、反爬差异、导出与对账
- 不公开：核心实现代码、密钥、环境样本、可直接复用的成品

---

## English

> Public and authorized airline data collection: flight schedules, status, fares, cabins, taxes, refund/change and baggage rules; supports static pages, dynamic rendered pages, public APIs / JSON, and scheduled file sync, cleaned into Excel / CSV / API / dashboards.

**Keywords**: `airline crawler` · `flight crawler` · `flight data` · `flight schedule` · `flight status` · `airfare` · `cabin` · `refund and change rules` · `web scraping` · `Python` · `Playwright` · `Requests` · `pandas` · `SQLite` · `NDC` · `GDS`

### Problems this work addresses

- Flight list and detail fields differ across airline sites; airport codes, times, and cabin mappings are inconsistent
- Pages are dynamically rendered and plain `requests` cannot fetch data; scrolling, expanding, and network response capture are needed
- Fares, cabins, taxes, and refund rules are scattered across endpoints or files
- Pagination, time zones, overnight flights, codeshare flights, and stopover segments are messy to handle
- Need scheduled full / incremental sync, retries, logging, and reconciliation
- Airline international sites use Imperva reese84 / Akamai / Cloudflare, making public page collection unstable
- Final output must be Excel / CSV / API / dashboards with fixed fields and clear acceptance criteria

### What I did

#### Data scope

- **Schedules / status**: flight number, airline, origin / destination airport, scheduled / actual time, delay, cancellation, status
- **Fares / cabins / taxes**: route, cabin, price, taxes, currency, validity
- **Refund / change / baggage rules**: refund, change, baggage allowance, rule text
- **Routes / airports**: destinations, airport info, transfers / stops / codeshare flights
- **Authorized distribution / reconciliation files**: agent or airline partner files, field conversion

#### Collection methods

- **Static pages / lists / details**: pagination, field extraction, link completion, encoding handling
- **Dynamic rendered pages**: Playwright rendering, waiting, scrolling, expanding, network response capture
- **Public APIs / JSON**: request analysis, pagination parameters, field mapping, error code handling
- **Files / scheduled sync**: CSV / Excel / SFTP, full / incremental sync, retries, logging, reconciliation
- **International site anti-bot adaptation**: public airline data collection under Imperva reese84, Akamai Bot Manager, Cloudflare, and other forms, using pure protocol / environment patching ideas (see related topics below)

#### Cleaning and delivery

- Field standardization: airport and airline codes, unified time and currency, cabin mapping, codeshare / stopover expansion
- Data quality: deduplication, null / anomaly flags, timezone normalization, sync latency and reconciliation stats
- Outputs: Excel / CSV, JSON API, SQLite, dashboards / alerts
- Engineering: Windows / Linux deployment, config files, logs, documentation, scheduled jobs

### Selected work (anonymized)

- Flight search / fare data collection and field normalization for multiple airline international sites, covering Imperva reese84, Akamai Bot Manager, Cloudflare, and other anti-bot forms
- Structured extraction and export of schedules, status, cabins, and refund / baggage rules
- Unified cleaning and scheduled sync across public pages, public APIs / JSON, and partner files
- Outputs delivered as Excel / CSV / API / dashboards with fixed fields, auditability, and reconciliation

### Compliance boundaries

- Only **public pages** or data sources with **authorization / partnership proof**; respect site terms, robots, and authorized scope
- Not doing: logged-in / member / paywalled data, brute-forcing CAPTCHAs, bulk accounts, non-public fares, or passenger personal data
- Rate-limit requests and never bypass authorization boundaries; anti-bot differences are studied only for public-data accessibility

> Only approach and metrics are documented here; core implementation code, keys, target domains, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: airline data schema, dynamic page / API collection, cleaning and scheduled sync, anti-bot differences, export and reconciliation
- Not shared: core implementation code, keys, environment samples, or ready-to-use end products

> For public data or authorized data sources only; no attack tools for unauthorized targets.
