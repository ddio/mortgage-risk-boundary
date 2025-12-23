# UI Style Brief（Tailwind Default Only, rem-based）

## 核心立場（給 agent 的第一段）

```txt
This UI must look serious, structural, and non-decorative.
Use only Tailwind default utilities.
No custom theme, no custom colors, no shadows, no rounded corners.
Spacing and typography must be expressed in rem semantics.
The interface should feel closer to an engineering dashboard or legal document,
not a consumer product.
```

---

## 色彩使用規則（Tailwind 預設）

### 背景

* Page background

  ```txt
  bg-gray-100
  ```
* 主 section

  ```txt
  bg-white border border-gray-900
  ```
* 次層 section

  ```txt
  bg-gray-50 border border-gray-800
  ```
* 第三層 / 子群組

  ```txt
  bg-white border border-gray-700
  ```

⚠️ 規則：

* 不使用 `bg-black`
* 不使用任何 accent color（red / blue / amber…）
* 邊框顏色 **比背景深一級**，用來表達結構層級

---

## 文字階層（rem 語義，對應 Tailwind 預設）

### 標題

```txt
H1: text-2xl font-bold text-gray-900   (≈ 1.5rem)
H2: text-xl  font-semibold text-gray-900 (≈ 1.25rem)
H3: text-base font-semibold text-gray-900 (≈ 1rem)
```

### 內文

```txt
Body: text-sm text-gray-800 leading-relaxed (≈ 0.875rem)
Small: text-xs text-gray-600 (≈ 0.75rem)
Meta: text-[0.6875rem] text-gray-500
```

⚠️ 規則：

* 不用 italic
* 不用 letter-spacing
* 強調只能用 `font-semibold` 或位置
* 不用彩色文字表達狀態

---

## 留白與節奏（全部用 rem）

Tailwind 預設 spacing 已是 rem，**只允許用以下級距**

```txt
space-2  → 0.5rem
space-4  → 1rem
space-6  → 1.5rem
space-8  → 2rem
space-12 → 3rem
```

### 區塊規則

* Page padding

  ```txt
  p-8   (2rem)
  ```
* 主 section padding

  ```txt
  p-6   (1.5rem)
  ```
* 次層 section padding

  ```txt
  p-4   (1rem)
  ```
* 區塊間距

  ```txt
  space-y-8
  ```

> 原則：
> **寧可多留白，不要密集**
> 留白是嚴肅感的一部分

---

## 邊框與形狀（零裝飾）

```txt
rounded-none
shadow-none
```

* 所有 container、input、button 都必須 `rounded-none`
* 不使用 `ring-*` 作裝飾
* focus 只允許明確邊線

---

## 表單元素（功能優先）

### Input / Select

```txt
h-9
border border-gray-900
bg-white
text-sm
rounded-none
focus:outline-none
focus:border-black
```

### Checkbox / Radio

* 預設樣式即可
* 不客製、不美化

---

## Button（只准兩種）

### Primary

```txt
bg-black text-white
border border-black
px-4 py-2
text-sm
rounded-none
```

### Secondary

```txt
bg-transparent text-black
border border-black
px-4 py-2
text-sm
rounded-none
```

⚠️ 規則：

* 不用 hover animation
* hover 只改 `bg-gray-100` 或 `bg-gray-900`
* 不用 disabled 灰階特效（只用 opacity）

---

## Section 結構範例（三層）

```txt
<div class="bg-white border border-gray-900 p-6 space-y-6">
  <h2 class="text-xl font-semibold text-gray-900">Section</h2>

  <div class="bg-gray-50 border border-gray-800 p-4 space-y-4">
    <h3 class="text-base font-semibold text-gray-900">Sub-section</h3>

    <div class="bg-white border border-gray-700 p-4">
      <p class="text-sm text-gray-800">
        Content block
      </p>
    </div>
  </div>
</div>
```

---

## 禁止事項（Hard No）

❌ 不使用：

* `shadow-*`
* `rounded-*`
* `bg-gradient-*`
* `transition-*`
* `animate-*`
* icon 當裝飾（只能功能性）

---

## Agent 自我檢查（一定要過）

```txt
Ask yourself:
- Does this UI rely on borders and spacing rather than color?
- Would this feel appropriate in a regulatory or engineering context?
- Is anything trying to "look nice" instead of "be clear"?
```

如果有任何一題回答「no」，就改。

---

## 一句給 agent 的最終指令

```txt
Use Tailwind defaults only.
Express hierarchy through spacing, borders, and typography.
No decoration, no persuasion, no comfort.
```
