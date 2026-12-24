# java-backend for Claude Code and Codex

[![Validate](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/xinqilin/java-backend-skills/actions/workflows/validate.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

繁體中文 | [English](./README.md)

**一個 Claude Code 和 Codex 都能用的 plugin，用資深後端工程師的方式審查、測試、設計 Spring Boot 服務：清楚知道 Spring Data JPA、Hibernate、MySQL、PostgreSQL 在並行和高負載下的實際行為。**

## 做深，不做廣

這個 plugin 只涵蓋一個技術組合，但做得很深：Java 21+ 上的 Spring Boot 4（4.2，並註明 3.x 的差異）、Spring Data JPA / Hibernate 7、MySQL 9.7 LTS（並註明 8.4 的差異）、PostgreSQL 19。圍繞這個技術組合，也涵蓋碰到資料庫的架構決策：rolling deploy 期間的 schema 變更、快取、呼叫其他服務，以及 API 約定。裡面每一句關於行為的描述，都對照過原廠文件或原始碼，每份 reference 檔都列出來源。

它會檢查的問題：

- **看起來正確的 lost update**：包在 `@Transactional` 裡的「讀出、修改、寫回」，在 MySQL 的 REPEATABLE READ 下照樣會少算錢；PostgreSQL 的 REPEATABLE READ 則會丟出 40001。plugin 會看你用的是哪一個資料庫。
- **Write skew**：兩個請求各自通過檢查，合起來卻破壞了規則。plugin 會指出該用哪一種防護：SERIALIZABLE 搭配重試、加鎖，或 constraint。
- **和版本有關的 JPA 行為**：collection fetch join 搭配 `Pageable`，在 Hibernate 7.4 之前會在記憶體裡分頁，7.4 起改在資料庫端分頁（MySQL、PostgreSQL）。`IDENTITY` 主鍵會悄悄讓批次 INSERT 失效。
- **Index 設計**：等值欄位在前、範圍或排序欄位在後，而不是「選擇性最高的欄位放最前面」。也清楚 MySQL 隱式型別轉換的陷阱，以及 online DDL 的 metadata lock。
- **從程式碼判斷 index**：`/java-backend:review-indexes` 會列出一張表收到的所有查詢（derived method、`@Query`、Specification、SQL 字串，以及 Hibernate 自己發出的 SQL），標出每條查詢用到哪個 index，再提出能涵蓋全部查詢的最小 index 組合。它知道 `findByEmailIgnoreCase` 會產生 `UPPER(email)`，也知道 `FOR UPDATE` 沒有可用的 index 時，InnoDB 會鎖住掃描到的每一列。
- **測試抓不到、上線才爆的變更**：舊版本還在跑時，用一個 migration 直接改欄位名稱；在 transaction 裡 `@CacheEvict`，讓舊值又被放回快取（而 Spring Boot 的 Redis 快取預設永不過期）；HTTP client 沒設 timeout；`@Retryable` 維持預設，什麼 exception 都重試。
- **改 entity 卻蓋掉 atomic update**：`decrementStock` 單獨看是安全的，直到另一個 transaction 載入同一列、改了價格，Hibernate 把所有欄位寫回去，連舊的庫存也一起寫回。
- **升級 Boot 4 之後 JSON 的變化**：少傳一個 `int`，Boot 3 當成 `0`，Jackson 3 直接拒絕；enum 改用 `toString()` 輸出；沿用舊 import 的 `@JsonSerialize` 會被忽略。plugin 裡有完整的前後對照表，在 Boot 3.5 和 4.2 上實測，也包含 JSON 欄位和 Redis。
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

`plugins/java-backend/evals/` 有 23 個 case。其中 11 個測核心陷阱：MySQL 的 lost update、PostgreSQL 的 write skew、fetch join 分頁、IDENTITY 批次寫入、複合 index 順序、Spring Boot 4 測試、從 repository 稽核 index、沒有 index 的 locking read、covering index 與回表、transaction 裡的 cache eviction、rolling deploy 期間改欄位名稱。另外 4 個要靠版本相關的事實才答得對：Spring Boot 的 Redis 快取上的 `sync = true`、Spring Framework 7 的 `@Retryable` 包住付款流程、在 PostgreSQL 19 replica 上做到 read-your-writes，以及把 `Page` 當成 JSON 約定。還有 4 個是 2.4.0 新增的：改 entity 蓋掉計數欄位、載入 entity 之後才加鎖、`save()` 負責發布 domain event，以及升級 Boot 4 後的 Jackson 3 預設值。另外 4 個是在下面的測試之後才寫的，還沒有結果：從 JSON 欄位刪掉屬性、不存型別的 Redis serializer、舊的 `spring.jackson.*` 設定，以及 Flyway 的 lock 遇上 `CREATE INDEX CONCURRENTLY`。每個 case 裝 plugin 和不裝 plugin 各跑 3 次：

```bash
claude plugin eval plugins/java-backend --runs 3 --model sonnet --judge-model haiku --max-cost-usd 10 --no-publish
```

`--model` 請填你平常用的模型（例如 `--model opus`）：不同模型的結果不同，下面兩組數據就是例子。請在一般的 terminal 執行。在 Claude Code 的 sandbox 裡，每次執行都會在準備階段因 `EPERM` 失敗，因為 harness 會在 `/tmp` 底下建立暫存目錄。

### Opus 5.6

2026-12-24，plugin 2.4.0、Claude Code 2.1.358、`--model claude-opus-5-6`、judge 用 `haiku`，共 114 次執行，$16.33。沒列出的 16 個 case，裝不裝 plugin 都是 1.00：

| Case | 裝 plugin | 不裝 | Δ |
|------|-----------|------|---|
| `retryable-charge` | 1.00 | 0.89 | +0.11 |
| `write-test-boot4` | 1.00 | 0.92 | +0.08 |
| `boot4-jackson-defaults` | 0.50 | 1.00 | -0.50 |

19 個 case 的平均 Δ 是 -0.02。這代表什麼、不代表什麼：

- 貼一段程式碼直接提問時，這些 case 考的內容 Opus 5.6 本來就會，連 Sonnet 需要 plugin 才答得出來的新事實也一樣。兩個正的差距都只是 3 次裡差 1 次，在雜訊範圍內。
- -0.50 來自一條 regex，它要求答案寫出 `FAIL_ON_NULL_FOR_PRIMITIVES` 這個名稱。6 次的說明 judge 都判定正確，只是裝 plugin 的答案解釋了 400 的原因，卻沒寫出設定名稱。現在 skill 已補上名稱，regex 也拿掉了，因為內容本來就由 judge 評分。表格保留當時量到的分數。
- 裝 plugin 的執行，成本大約是兩倍（$0.19 比 $0.10），時間是 28 秒比 25 秒。
- 有檢查 skill 觸發的 42 次執行裡，37 次有載入知識 skill。`save-publishes-event` 一次都沒有。
- 這套 eval 沒有測審查指令在整個專案上的表現。

### Sonnet

2026-12-05，涵蓋當時的 15 個 case（plugin 2.3.0、Claude Code 2.1.337、`--model sonnet`、judge 用 `haiku`，共 90 次執行，$4.60）。沒列出的 11 個 case，裝不裝 plugin 都是 1.00：

| Case | 裝 plugin | 不裝 | Δ |
|------|-----------|------|---|
| `redis-sync-stampede` | 1.00 | 0.50 | +0.50 |
| `page-json-contract` | 1.00 | 0.67 | +0.33 |
| `retryable-charge` | 0.89 | 0.56 | +0.33 |
| `write-test-boot4` | 0.75 | 0.75 | 0.00 |

15 個 case 的平均 Δ 是 +0.08。這代表什麼、不代表什麼：

- 核心陷阱已經考不倒模型：不裝 plugin 的 Sonnet 也答得出來。這些 case 留著當回歸測試。
- 當答案取決於較新、和版本有關的事實，而且 plugin 的知識有被載入時，plugin 就領先。在 `redis-sync-stampede` 裡，裝 plugin 的每次執行都指出 Spring Boot 的 Redis 快取在 `sync = true` 時完全不上鎖，連單一 instance 內也不會；不裝 plugin 的執行沒有一次講到這點，其中 2 次還說 `sync = true` 能保護單一 JVM 或 instance。在 `retryable-charge` 裡，裝 plugin 的每次執行都明確指出 Spring Framework 7 的 `@Retryable` 包在 `@Transactional` 外層，所以每次重試都是新的 transaction，會再送出一次扣款；唯一的失分是 timeout 的 regex，那次答案寫的是「connect or read timeout」，沒被比對到。在 `page-json-contract` 裡，裝 plugin 的每次執行都建議改用 `PagedModel` 或 `VIA_DTO`；不裝的 3 次中有 2 次沒有。
- 同一天稍早的一次執行，平均 Δ 是 0.00。直接提問時知識 skill 常常沒被載入，而快取規則被載入時，關於 `sync = true` 的那句話又被誤讀。之後 skill 的 description 改成以程式碼裡會出現的 annotation 和 API 開頭，PostgreSQL 19 `WAIT FOR LSN` 的規則從 reference 檔移進 skill 本身，`sync = true` 的規則也重寫了。
- 知識仍然不一定會自動載入：`lost-update-mysql`、`locking-read-no-index`、`rename-column-rolling-deploy` 沒有任何一次載入 skill（不過這些 case 本來就會通過）。審查指令不受這點影響：它們的 agent 一開始就預先載入了相關知識。
- ±0.17 的差距等於 3 次裡差 1 次，在只跑 3 次的雜訊範圍內。`replica-read-your-writes-pg19` 就是例子：不裝 plugin 時，這次 3 次都提到 `WAIT FOR LSN`，稍早那次只有 1 次。
- `write-test-boot4` 兩組都是 0.75：每次都多寫了「id 不是數字時回 400」的測試（由 Spring MVC 產生），judge 把它算成 controller 沒有的情境。2.4.0 已修正這個 grader，以及上面提到的 timeout regex。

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
