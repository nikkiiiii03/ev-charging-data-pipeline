# EV Charging Event Storage and Analytics | 电动车充电事件存储与分析

[English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

## English

### Overview

This project examines how to store, validate, and analyse simulated EV charging activity. Station catalogue identifiers link price updates, session starts, meter readings, and session ends to station records. The implementation uses Python for ingestion, MQTT for local message replay, and DuckDB and SQL for storage and analysis.

### Architecture and data integrity

A station catalogue and a simulated event stream feed the pipeline. The event writer validates required fields and station references before storing a new event. A repeated ID with the same payload leaves the database unchanged. A repeated ID with different content is rejected and the original row stays intact. File replay and local MQTT use the same write rules in the portfolio implementation.

The analytical views show current tariffs, connector occupancy, completed-session energy and cost, and readings for open sessions. Occupancy uses simulated connector capacity. Completed-session energy comes from end events. [Architecture and conceptual database design](docs/technical-overview.md)

### Validation and limitations

The historical project exercised MQTT and checked stored events against a bounded simulated replay. A separate portfolio demo used 13 events across three fictional station records. File replay stored all 13 and skipped all 13 on a second pass. A local MQTT run stored the same 13 events, with zero differences in IDs, payloads, or typed fields in the verifier.

These checks cover a single-writer demonstration. Broker outages, crash recovery, and concurrent writers remain subjects for further evaluation.

### Source Code Availability

This repository presents the technical methodology, project architecture, and selected results. The full implementation is not publicly available but may be provided for technical review upon request, subject to applicable permissions.

[Sources and licensing](docs/references.md)

---

## 简体中文

### 项目概述

本项目研究如何存储、校验和分析模拟电动车充电活动。系统使用站点目录标识，将价格更新、会话开始、计量读数和会话结束关联到站点记录。实现使用 Python 接收事件、MQTT 进行本地消息回放、DuckDB 和 SQL 完成存储与分析。

### 系统架构与数据完整性

站点目录和模拟事件流为管线提供输入。事件写入模块先校验必填字段和站点引用，再存储新事件。相同 ID 和载荷再次到达时，数据库状态保持不变。相同 ID 的载荷有差异时，系统拒绝写入并保留原记录。作品集实现的文件回放和本地 MQTT 回放使用同一套写入规则。

分析视图提供当前价格、连接器占用率、已结束会话的电量与费用，以及活动会话的计量读数。占用率采用模拟连接器容量，已结束会话的电量来自会话结束事件。[系统架构与概念数据库设计](docs/technical-overview.md)

### 验证结果与局限

历史项目使用 MQTT，并将特定时间窗口内的模拟回放与存储结果进行核对。独立的作品集示例使用三个虚构站点记录及 13 条事件。首次文件回放写入 13 条，第二次跳过全部 13 条。本地 MQTT 回放也写入同样的 13 条，核验结果显示事件 ID、载荷和类型化字段均无差异。

这些验证覆盖单写入进程的演示。Broker 中断、崩溃恢复和并发写入仍有待进一步评估。

### 源代码说明

本仓库主要展示项目技术方法、系统架构及部分实验成果。完整源代码暂不公开，在获得相关许可的情况下，可应请求提供技术审查。

[参考资料与数据许可](docs/references.md)

---

## 繁體中文

### 專案概述

本專案研究如何儲存、驗證及分析模擬電動車充電活動。系統使用站點目錄識別碼，將價格更新、工作階段開始、計量讀數及工作階段結束關聯到站點記錄。實作用 Python 接收事件、MQTT 進行本機訊息回放、DuckDB 和 SQL 完成儲存與分析。

### 系統架構與資料完整性

站點目錄和模擬事件流提供管線所需的輸入。事件寫入模組先驗證必填欄位與站點參照，再儲存新事件。相同 ID 和載荷再次送達時，資料庫狀態維持不變。相同 ID 的載荷有差異時，系統拒絕寫入並保留原記錄。作品集實作的檔案回放與本機 MQTT 回放採用同一套寫入規則。

分析檢視提供目前價格、連接器占用率、已結束工作階段的電量與費用，以及進行中工作階段的計量讀數。占用率採用模擬連接器容量，已結束工作階段的電量來自結束事件。[系統架構與概念資料庫設計](docs/technical-overview.md)

### 驗證結果與限制

歷史專案使用 MQTT，並將特定時間範圍內的模擬回放與儲存結果逐筆核對。獨立的作品集範例使用三筆虛構站點記錄及 13 筆事件。第一次檔案回放寫入 13 筆，第二次跳過全部 13 筆。本機 MQTT 回放也寫入同樣的 13 筆，核驗結果顯示事件 ID、載荷和定型欄位均無差異。

這些驗證涵蓋單一寫入程序的示範。Broker 中斷、非正常關閉後的復原和並行寫入仍有待進一步評估。

### 原始碼說明

本儲存庫主要展示專案技術方法、系統架構及部分實驗成果。完整原始碼暫不公開，在取得相關授權的情況下，可應要求提供技術審查。

[參考資料與資料授權](docs/references.md)
