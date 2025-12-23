好，那我直接給你 **「第一版文字 wireframe（Text Wireframe v1）」**。
這份的定位是：**設計師拿到就能畫、工程師看了不會誤會、你之後改也知道該改哪一塊**。

不談風格、不談顏色、不談元件，只談 **區塊順序 × 相對權重 × 語義**。

---

# Text Wireframe v1（POC）

> 讀法說明
>
> * `===`：頁面層級
> * `---`：區塊
> * `[weight: X]`：視覺與注意力權重（相對值，不是像素）

---

## P0｜現實建模頁（S0）

```
=== Page: Model the Reality ===

--- Context / Framing Copy [weight: 2]
「為了計算最壞情況，我需要以下條件。
這些資料只用來描述現實，不代表任何選擇。」

--- Input: Personal & Loan Data [weight: 5]
- 年齡
- 性別
- 貸款金額
- 利率
- 貸款年期

--- Primary Action [weight: 1]
[ 繼續，看清楚最壞情況 ]
```

**設計重點**

* 這一頁 **80% 都是輸入**
* 不要有任何「結果感」

---

## P1｜最壞情況頁（S1）

```
=== Page: Reality Shock ===

--- Scenario Title [weight: 2]
「如果你今天死亡」

--- Main Visualization: MRCU Only [weight: 6]
- 未覆蓋風險（時間序列）
- 無控制、無互動

--- Reality Note [weight: 1]
「這裡尚未考慮任何保險或投資。
只是描述在這個現實條件下，會發生什麼事。」

--- Acknowledgement Action [weight: 1]
[ 我理解這是事實，繼續 ]
```

**設計重點**

* 視覺焦點只有一件事：**缺口**
* 這一頁不該「好看」，而該「清楚」

---

## P2｜時間形狀頁（S2）

```
=== Page: Risk Over Time ===

--- Framing Copy [weight: 1]
「風險不是一個點，是一段時間。」

--- Main Visualization: MRCU Over Full Timeline [weight: 6]
- 完整時間軸
- Hover / scrub 顯示單一年份數值

--- Time Insight Copy [weight: 2]
「每一年，最壞情況都不一樣。」

--- Forward Action [weight: 1]
[ 繼續，看清楚我是靠什麼撐住的 ]
```

**設計重點**

* 不准「幫使用者下結論」
* 使用者要自己發現前段/後段差異

---

## P3｜覆蓋真相頁（S3）

```
=== Page: Coverage Truth ===

--- Coverage Framing Copy [weight: 2]
「如果最壞情況發生，
你打算靠什麼撐住？」

--- Coverage Decomposition Visualization [weight: 4]
- 保險覆蓋
- 自留資產
- 未覆蓋

--- Coverage Inputs [weight: 4]
[ 房貸壽險 ]
- 保額
- 年期

[ 定期壽險 ]
- 保額
- 年期
- 新增另一段時間

[ 自留資產假設 ]
- 初始資產
- 報酬率選項（4 / 6 / 8）

--- Forward Action [weight: 1]
[ 繼續，說清楚我願意承擔到哪裡 ]
```

**設計重點**

* 輸入是「承認」，不是「修正」
* 覆蓋視覺一定要比輸入更醒目

---

## P4｜風險承諾頁（S4）

```
=== Page: Risk Commitment ===

--- Commitment Framing Copy [weight: 2]
「你願意承擔多少未覆蓋風險？
這不是建議，是你的承諾。」

--- Commitment Visualization [weight: 5]
- 覆蓋後 MRCU
- 一條「可承擔上限線」

--- Consistency Feedback [weight: 2]
- 一致 / 不一致
（無好壞評價）

--- Forward Action [weight: 1]
[ 繼續，看清楚這個選擇的代價 ]
```

**設計重點**

* 這一頁要讓人「慢下來」
* 預期使用者會卡住，這是成功訊號

---

## P5｜代價與方案頁（S5）

```
=== Page: Friction & Strategy ===

--- Framing Copy [weight: 2]
「為了守住這個承諾，
你願意付出什麼代價？」

--- Strategy Builder [weight: 4]
[ 房貸壽險 ]
- 保額
- 年期

[ 定期壽險 ]
- 保額
- 年期
- 可多筆

[ 自留資產假設 ]
- 報酬率選項

--- Consequence Visualization [weight: 4]
- 年度現金流摩擦
- 剩餘未覆蓋 MRCU

--- Commitment Change Entry [weight: 1]
「你正在重新定義自己的承諾」
[ 我理解這是在改變承諾 ]
```

**設計重點**

* 左邊（手機版上方）是「我怎麼做」
* 右邊（手機版下方）是「結果長怎樣」
* 不要讓方案看起來像商品卡片

---

## 全站一致的 3 個版面鐵律

1. **視覺權重永遠給「事實與後果」，不是控制項**
2. **只要出現費用，就不能再出現建議語言**
3. **每一頁都能用一句話回答：
   「使用者此刻在為哪件事負責？」**

---
