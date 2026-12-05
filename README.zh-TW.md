# java-backend for Claude Code and Codex

[![Validate](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

繁體中文 | [English](./README.md)

**一個 Claude Code 和 Codex 都能用的 plugin，用資深後端工程師的方式審查、測試、設計 Spring Boot 服務：清楚知道 Spring Data JPA、Hibernate、MySQL、PostgreSQL 在並行和高負載下的實際行為。**

## 做深，不做廣

這個 plugin 只涵蓋一個技術組合，但做得很深：Spring Boot 4.2（並註明 3.x 的差異）、Spring Data JPA / Hibernate 7、MySQL 9.7 LTS（並註明 8.4 的差異）、PostgreSQL 19。圍繞這個技術組合，也涵蓋碰到資料庫的架構決策：rolling deploy 期間的 schema 變更、快取、呼叫其他服務，以及 API 約定。裡面每一句關於行為的描述，都對照過原廠文件或原始碼，每份 reference 檔都列出來源。

一般審查常漏掉、它能抓到的問題：

- **看起來正確的 lost update**：包在 `@Transactional` 裡的「讀出、修改、寫回」，在 MySQL 的 REPEATABLE READ 下照樣會少算錢；PostgreSQL 的 REPEATABLE READ 則會丟出 40001。plugin 會看你用的是哪一個資料庫。
- **Write skew**：兩個請求各自通過檢查，合起來卻破壞了規則。plugin 會指出該用哪一種防護：SERIALIZABLE 搭配重試、加鎖，或 constraint。
- **和版本有關的 JPA 行為**：collection fetch join 搭配 `Pageable`，在 Hibernate 7.4 之前會在記憶體裡分頁，7.4 起改在資料庫端分頁（MySQL、PostgreSQL）。`IDENTITY` 主鍵會悄悄讓批次 INSERT 失效。
- **Index 設計**：等值欄位在前、範圍或排序欄位在後，而不是「選擇性最高的欄位放最前面」。也清楚 MySQL 隱式型別轉換的陷阱，以及 online DDL 的 metadata lock。
- **從程式碼判斷 index**：`/java-backend:review-indexes` 會列出一張表收到的所有查詢（derived method、`@Query`、Specification、SQL 字串，以及 Hibernate 自己發出的 SQL），標出每條查詢用到哪個 index，再提出能涵蓋全部查詢的最小 index 組合。它知道 `findByEmailIgnoreCase` 會產生 `UPPER(email)`，也知道 `FOR UPDATE` 沒有可用的 index 時，InnoDB 會鎖住掃描到的每一列。
- **測試抓不到、上線才爆的變更**：舊版本還在跑時，用一個 migration 直接改欄位名稱；在 transaction 裡 `@CacheEvict`，讓舊值又被放回快取（而 Spring Boot 的 Redis 快取預設永不過期）；HTTP client 沒設 timeout；`@Retryable` 維持預設，什麼 exception 都重試。
- **Spring Boot 4 的測試**：用 `@MockitoBean` 取代已移除的 `@MockBean`、知道 test slice 搬過 package、會用 Testcontainers 2，並寫出真正證明得了東西的並行測試。

## 安裝

在 Claude Code 裡執行：

```text
/plugin marketplace add xinqilin/java-backend-skills
/plugin install java-backend@xinqilin
```

plugin 的 `version` 變更時才會收到新版。可以執行 `claude plugin update java-backend@xinqilin`，或在 `/plugin` → **Marketplaces** → `xinqilin` 開啟自動更新。

建議搭配官方的 Java language server plugin，讓 Claude 改完程式碼就能看到編譯錯誤：

```text
/plugin install jdtls-lsp@claude-plugins-official
```

需要先把 `jdtls` 裝在 `PATH` 上。

### Codex

Codex 讀的是同一個 marketplace（以 codex-cli 0.160.1 測試過）：

```bash
codex plugin marketplace add xinqilin/java-backend-skills
codex plugin add java-backend@xinqilin
```

用名稱呼叫 skill，例如 `$java-backend:code-review src/main/java/com/example/OrderService.java`。和 Claude Code 的差異：

- Codex 不會載入 plugin 的 agent，所以審查指令會在你的對話裡執行，而不是在唯讀的小幫手裡。每個指令會自己去讀對應 agent 的說明和知識檔；能不能改檔案，取決於你的 Codex sandbox 設定。
- 只是提問時，知識不一定會自動載入；想確定用上，就直接指名 skill。
- 下面的 eval 只能在 Claude Code 上跑。

## 指令

| 指令 | 做什麼 | 在哪裡執行 |
|------|--------|-----------|
| `/java-backend:code-review [path]` | 審查 Java 程式碼：先看資料存取和交易，再看 Clean Code 和過度設計 | `code-reviewer`（唯讀） |
| `/java-backend:review-pr [pr \| branch] [base]` | 審查 GitHub PR（透過 `gh`）或 branch 差異 | `code-reviewer`（唯讀） |
| `/java-backend:review-test [path]` | 審查測試是否涵蓋真實行為，以及 Spring 測試的陷阱 | `test-reviewer`（唯讀） |
| `/java-backend:write-test [class]` | 依專案慣例寫測試，並執行到全部通過 | 你的對話 |
| `/java-backend:review-indexes [entity \| repository \| table]` | 列出程式碼對一張表發出的所有查詢，逐一對照現有 index，提出最小的 index 組合和安全的上線方式 | `data-architect`（唯讀） |
| `/java-backend:optimize-query [query \| file]` | 從執行計畫找出真正的瓶頸，提出可量測的改善 | `data-architect`（唯讀） |
| `/java-backend:design-solution [requirement]` | 設計功能，明確寫出一致性防護和可執行的計畫 | 你的對話 |

也可以直接問（「幫我 review 這個 service」、「這個查詢為什麼慢？」），相關知識會在需要時自動載入。

## 運作方式

每個審查指令都在一個唯讀的小幫手 agent 裡執行，開工前就已載入相關知識：交易與隔離等級、JPA/Hibernate、SQL 效能、schema 變更、快取、對外呼叫與 API 設計、測試，以及 Spring Boot 的版本差異。給建議之前，它會先讀你的 `pom.xml` 或 `build.gradle` 和 `application.yml`，讓建議符合你的 Spring Boot、Hibernate 和資料庫版本。

核心觀念的圖解說明（中英雙語）：**https://xinqilin.github.io/java-backend-skills/**

## Eval

`plugins/java-backend/evals/` 有 11 個 case（MySQL 的 lost update、PostgreSQL 的 write skew、fetch join 分頁、IDENTITY 批次寫入、複合 index 順序、Spring Boot 4 測試、從 repository 稽核 index、沒有 index 的 locking read、covering index 與回表、transaction 裡的 cache eviction、rolling deploy 期間改欄位名稱）。每個 case 都會和「沒裝 plugin」的對照組比較：

```bash
claude plugin eval plugins/java-backend --runs 3 --model sonnet --judge-model haiku --max-cost-usd 15 --no-publish
```

第一次完整跑完後，結果會公布在這裡。

## 常見問題

**和 Claude Code 內建的 `/code-review` 有什麼不同？**
內建的審查會找出 diff 裡的正確性 bug，適用任何語言。`java-backend` 補上它沒有的技術知識：各資料庫的隔離語意、Hibernate 各版本的行為、Spring Boot 3 和 4 的 API 差異。兩者可以一起用。

**它用什麼語言回答？**
跟你一樣。plugin 的檔案是英文寫的，但每個指令都會用你提問的語言回答。

**它會改我的程式碼嗎？**
審查和分析類的指令都是唯讀的。`/java-backend:write-test` 和 `/java-backend:design-solution` 在你的對話裡執行，每次修改你都看得到，也要經過你同意。

**從 1.x（`bill-*` plugin）升級？**
請看 [CHANGELOG.md](CHANGELOG.md#upgrading-from-1x)。

## 貢獻

附上官方來源的修正，是最有價值的貢獻。請看 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權

Copyright 2025-2026 Bill Lin。以 [Apache License 2.0](LICENSE) 授權。
