# AParser

![AParser by Nicromis, lead discovery and qualification](assets/aparser-banner.png)

## Product Overview

AParser is a commercial desktop application by Nicromis for discovering, qualifying, and reviewing business leads. Teams define a target audience, collect candidate records from configured sources, and work through a shortlist with lead scores, conversation stages, and campaign activity in one workspace.

```mermaid
flowchart LR
    Product["AParser<br/>Proprietary Automation Engine"]
    Product --- Campaigns["Campaign management"]
    Product --- Discovery["Lead discovery and review"]
    Product --- FollowUp["Follow-up and handoff"]
    Product --- Analytics["Campaign analytics"]
```

## Key Features

| Workflow | What AParser provides |
|---|---|
| Campaign setup | Define an audience, reuse campaign profiles, and manage campaign settings. |
| Discovery | Find potential leads through Telegram and public web sources. |
| Lead review | Inspect lead scores and conversation stages. Use optional AI assistance for campaign drafting and follow-up. |
| Follow-up and handoff | Manage outreach and flag leads for personal follow-up. |
| Analytics | Review the campaign funnel, compare channels, and explore rejection reasons. |

## Technology Stack

AParser is built with C++17 and Qt 6 (Qt Quick and QML) for Windows.

## User Interface

These screenshots were captured from the Windows application in demo mode. All displayed records and figures are synthetic.

**Leads** — prioritized records, qualification stages, and the selected lead.

![AParser lead review with synthetic records](assets/leads-demo.png)

**Analytics** — a cropped view of the campaign funnel with illustrative counts.

![AParser analytics dashboard with synthetic demo figures](assets/analytics-demo.png)

## Project Status

AParser is proprietary software. Its source code is not publicly distributed. This showcase presents the product and its desktop interface.

## About Nicromis

Nicromis develops AParser. Learn more on the [Nicromis website](https://nicromis.ru).
