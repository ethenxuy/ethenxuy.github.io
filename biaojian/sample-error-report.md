# 商品目录清理样品 — 错误报告

样品数据为模拟数据（图片域名为 example.com 示例域名）。原始表 `messy-supplier.csv` 共 20 行数据、7 个商品（另有 1 行无标题孤儿行）；清理后 `cleaned-shopify.csv` 为 Shopify 产品 CSV 格式，共 18 行、7 个商品、18 个变体。

处理原则：能确定性修正的直接修正并记录；不确定的数据不猜——SKU、价格不编造，库存不明时填 0 占位（宁可显示缺货，也不虚报库存），坏图片链接移除。所有待确认项在下文逐条列出。

## 逐条问题与处理

行号指 `messy-supplier.csv` 的文件行号（第 1 行为表头，数据为第 2–21 行）。

| 行号 | 字段 | 问题 | 处理方式 |
|---|---|---|---|
| 2、20 | 整行 / SKU | 第 20 行与第 2 行完全重复，SKU `TOTE-BLK-001` 重复 | 已修正：第 20 行合并删除，保留第 2 行 |
| 2 | 商品名称 | 标题含 HTML 标签和多余空格 `<b>Canvas   Tote Bag</b>` | 已修正：`Canvas Tote Bag` |
| 2 | 选项值 | ` black ` 前后空格且全小写 | 已修正：`Black` |
| 2 | 描述 | 描述含 HTML，其他行是纯文本，格式不统一 | 已修正：统一为 Shopify Body (HTML) 的 `<p>...</p>` |
| 2–4 | 选项名 / 分类 | 同一商品选项名混用 `颜色/Color/colour`，分类混用 `bags/Bag > Tote/BAGS`，标题大小写不一 | 已修正：选项名统一 `Color`，Type 统一 `Bags`，标题统一 |
| 4 | 库存 | 米色款库存为空 | 待客户确认：库存填 0 占位，不猜实际库存 |
| 5–7 | 选项名 / 分类 | 马克杯选项名混用 `容量/Size/颜色`（实际是容量+颜色两个维度挤在一列），分类混用 `Kitchen / Mugs/厨房用品/mugs` | 已修正：拆为 Option1 `Size` + Option2 `Color`（蓝色款的 350ml 来自其描述原文，非推测），Type 统一 `Kitchen` |
| 6 | 选项值 / 价格 | `500 ML` 单位格式不一致；价格 `¥ 35.90` 带符号和空格 | 已修正：`500ml`，`35.90` |
| 7 | SKU | 蓝色马克杯 SKU 与第 5 行白色款重复 `MUG-350-WHT` | 待客户确认：SKU 留空、商品设为 draft，不编造新 SKU |
| 7 | 图片链接 | URL 含空格 `mug blue.jpg`，无效链接 | 待客户确认：图片移除，请提供正确链接 |
| 8–9 | 选项名 / 分类 | 手机支架选项名混用 `颜色/Finish`，分类混用 `Electronics/手机配件` | 已修正：选项名统一 `Finish`，Type 统一 `Electronics Accessories` |
| 9 | 价格 | 黑色款价格为 `$12.99`，与全表人民币不一致 | 待客户确认：价格留空、商品设为 draft，不自行换汇 |
| 10–12 | 选项名 / 分类 | 蜡烛选项名混用 `香型/Scent`，分类混用 `Home/家居香氛/Home Fragrance` | 已修正：选项名统一 `Scent`，Type 统一 `Home Fragrance` |
| 11 | 库存 / 价格 | 库存为文字「有货」；价格 `49元` 带单位 | 库存待客户确认（填 0 占位）；价格已修正为 `49.00` |
| 12 | 选项值 / 图片链接 | ` lavender ` 空格+小写；图片协议写错 `htp://` | 选项值已修正为 `Lavender`；图片待客户确认（已移除，不猜正确链接） |
| 13–14 | 选项名 / 分类 | 笔记本选项名混用 `颜色/Color`，分类混用 `Stationery/文具` | 已修正：选项名统一 `Color`，Type 统一 `Stationery` |
| 14 | 价格 | 蓝色笔记本价格为空 | 待客户确认：价格留空、商品设为 draft，不参考黑色款价格代填 |
| 15–17 | 选项名 / 分类 | 水瓶选项名混用 `颜色/Color/colour`，分类混用 `Drinkware/水杯/Outdoor > Bottles` | 已修正：选项名统一 `Color`，Type 统一 `Drinkware` |
| 16 | 库存 | 白色水瓶库存为「约50」，非确切数字 | 待客户确认：库存填 0 占位，不把约数当确切库存 |
| 17 | 库存 / 图片链接 | 绿色水瓶库存为负数 `-5`；图片为相对路径 `images/bottle-green.jpg` | 库存待客户确认（填 0 占位）；图片待客户确认（已移除） |
| 18–19 | 商品名称 / 价格 / 选项名 / 分类 | 台灯标题含 HTML `<i>LED Desk Lamp</i>`；价格 `¥1,299.00` 与 `1299元` 两种写法；选项名、分类中英混用 | 已修正：标题 `LED Desk Lamp`，价格统一 `1299.00`，选项名 `Color`，Type `Lighting` |
| 21 | 商品名称 / SKU | 无标题、无 SKU 的孤儿行（红色配件，来源不明） | 待客户确认：未进入清理后文件，单独列在此处，未静默删除；确认是哪个商品后再补入 |
| 2、4、6、8、11、16、18、19 | 价格 | 价格格式混乱：`¥39.00`、`¥ 35.90`、`49元`、`¥1,299.00` 等 | 已修正：全部规范为纯数字两位小数 |

共埋入并检出 14 类错误：重复 SKU、整行重复、价格格式混乱、币种不一致、价格缺失、库存为空、库存非数字、库存为负数、图片链接失效（空格/协议错误/相对路径）、选项名不一致、选项值大小写与单位不一致、必填字段缺失、分类不规范、标题 HTML 与多余空格。

## 行数核对（确保没有偷偷丢商品）

| 项目 | 行数 |
|---|---|
| 原始数据行 | 20 |
| 合并删除：完全重复行（第 20 行） | −1 |
| 排除待确认：无标题无 SKU 孤儿行（第 21 行） | −1 |
| 清理后数据行（= 变体数） | 18 |

清理后各商品变体数：Canvas Tote Bag 3、Ceramic Mug 3、Aluminum Phone Stand 2、Scented Candle 3、A5 Notebook 2、Insulated Water Bottle 750ml 3、LED Desk Lamp 2，合计 18。原始 7 个商品全部保留，无商品丢失；唯一未进入清理后文件的是第 21 行孤儿行，已在上表列明待确认。

## 修改记录汇总

- 价格规范化 8 行（另有 1 行在重复行内）；币种不一致 1 行留空待确认；价格缺失 1 行留空待确认。
- 选项名统一 7 个商品；分类（Type）统一 7 个商品；选项值大小写/空格修正 2 行，单位格式修正 1 行。
- 标题去 HTML/空格 2 个商品；描述统一为 Body (HTML)。
- 图片链接移除 3 条（失效格式），其余 15 条保留并生成 Image Alt Text。
- 库存 0 占位 4 行（空/文字/约数/负数各 1）；其余库存原样保留。
- 商品状态：4 个 active；3 个 draft（Ceramic Mug、Aluminum Phone Stand、A5 Notebook），因各有 1 个阻断导入的待确认字段。
- 新增 Shopify 字段：Handle（由标题生成）、Tags、Published、Variant Inventory Tracker/Policy、Variant Fulfillment Service、Image Position、Status。Vendor 原表没有，未编造，留空。

## 待客户确认清单（共 11 项）

阻断导入、必须先补的 3 项：

1. Ceramic Mug 蓝色款的正确 SKU（原表与白色款重复）。
2. Aluminum Phone Stand 黑色款的人民币价格（原表为 $12.99）。
3. A5 Notebook 蓝色款的价格（原表为空）。

不阻断导入、但会影响售卖的 8 项：

4. 4 个变体的实际库存（米色手提袋、檀香蜡烛、白色水瓶、绿色水瓶，现填 0 显示缺货）。
5. 3 个变体的正确图片链接（蓝色马克杯、薰衣草蜡烛、绿色水瓶，现无变体图）。
6. 第 21 行孤儿行是哪个商品（补齐标题和 SKU 后可并入）。

补齐前 3 项后，清理后文件即可导入 Shopify；其余项可导入后在后台补，或确认后由我们更新文件再导入。

## 校验脚本证据

`validate.py`（Python 标准库）对两份文件各跑一遍。计数口径：按问题出现次数计，重复行（第 20 行）的问题会再次计数。清理前 51 个问题；清理后剩 3 个，正好是上文 3 项阻断导入的待确认字段——即所有可确定性修正的问题已清零，剩下的都是不许猜的数据。

### 清理前：messy-supplier.csv

```text
== messy-supplier.csv (supplier) ==
data rows: 20, products: 7
  line 2 [category_inconsistent] 分类: product 'canvas tote bag' uses categories ['BAGS', 'Bag > Tote', 'bags']
  line 2 [description_html] 描述: description contains HTML while other rows are plain text
  line 2 [option_name_inconsistent] 选项名: product 'canvas tote bag' uses option names ['Color', 'colour', '颜色']
  line 2 [option_value_case] 选项值: option value ' black ' casing differs from other variants
  line 2 [option_value_spacing] 选项值: option value ' black ' has leading/trailing spaces
  line 2 [price_format] 价格: price '¥39.00' needs normalization to 39.00
  line 2 [title_html] 商品名称: title '<b>Canvas   Tote Bag</b>' contains HTML tags
  line 2 [title_spacing] 商品名称: title '<b>Canvas   Tote Bag</b>' has extra spaces
  line 4 [inventory_missing] 库存: inventory is blank (cannot be guessed)
  line 4 [price_format] 价格: price '¥39.00' needs normalization to 39.00
  line 5 [category_inconsistent] 分类: product 'ceramic mug' uses categories ['Kitchen / Mugs', 'mugs', '厨房用品']
  line 5 [option_name_inconsistent] 选项名: product 'ceramic mug' uses option names ['Size', '容量', '颜色']
  line 6 [option_value_unit] 选项值: option value '500 ML' unit format is inconsistent
  line 6 [price_format] 价格: price '¥ 35.90' needs normalization to 35.90
  line 7 [duplicate_sku] SKU: SKU 'MUG-350-WHT' already used on line 5
  line 7 [image_url_broken] 图片链接: image URL 'https://cdn.example.com/images/mug blue.jpg' is not a valid https image URL
  line 8 [category_inconsistent] 分类: product 'aluminum phone stand' uses categories ['Electronics', '手机配件']
  line 8 [option_name_inconsistent] 选项名: product 'aluminum phone stand' uses option names ['Finish', '颜色']
  line 8 [price_format] 价格: price '¥89.00' needs normalization to 89.00
  line 9 [price_currency] 价格: price '$12.99' is not in the catalog currency (CNY); conversion must be confirmed
  line 10 [category_inconsistent] 分类: product 'scented candle' uses categories ['Home', 'Home Fragrance', '家居香氛']
  line 10 [option_name_inconsistent] 选项名: product 'scented candle' uses option names ['Scent', '香型']
  line 11 [inventory_non_numeric] 库存: inventory '有货' is not an integer
  line 11 [price_format] 价格: price '49元' needs normalization to 49.00
  line 12 [image_url_broken] 图片链接: image URL 'htp://cdn.example.com/images/candle-lavender.jpg' is not a valid https image URL
  line 12 [option_value_case] 选项值: option value ' lavender ' casing differs from other variants
  line 12 [option_value_spacing] 选项值: option value ' lavender ' has leading/trailing spaces
  line 13 [category_inconsistent] 分类: product 'a5 notebook' uses categories ['Stationery', '文具']
  line 13 [option_name_inconsistent] 选项名: product 'a5 notebook' uses option names ['Color', '颜色']
  line 14 [price_missing] 价格: price is blank (cannot be guessed)
  line 15 [category_inconsistent] 分类: product 'insulated water bottle 750ml' uses categories ['Drinkware', 'Outdoor > Bottles', '水杯']
  line 15 [option_name_inconsistent] 选项名: product 'insulated water bottle 750ml' uses option names ['Color', 'colour', '颜色']
  line 16 [inventory_non_numeric] 库存: inventory '约50' is not an integer
  line 16 [price_format] 价格: price '¥79.00' needs normalization to 79.00
  line 17 [image_url_broken] 图片链接: image URL 'images/bottle-green.jpg' is not a valid https image URL
  line 17 [inventory_negative] 库存: inventory is negative (-5)
  line 18 [category_inconsistent] 分类: product 'led desk lamp' uses categories ['Lighting', '灯具']
  line 18 [option_name_inconsistent] 选项名: product 'led desk lamp' uses option names ['Color', '颜色']
  line 18 [price_format] 价格: price '¥1,299.00' needs normalization to 1299.00
  line 18 [title_html] 商品名称: title '<i>LED Desk Lamp</i>' contains HTML tags
  line 19 [price_format] 价格: price '1299元' needs normalization to 1299.00
  line 20 [description_html] 描述: description contains HTML while other rows are plain text
  line 20 [duplicate_row] -: exact duplicate of line 2
  line 20 [duplicate_sku] SKU: SKU 'TOTE-BLK-001' already used on line 2
  line 20 [option_value_case] 选项值: option value ' black ' casing differs from other variants
  line 20 [option_value_spacing] 选项值: option value ' black ' has leading/trailing spaces
  line 20 [price_format] 价格: price '¥39.00' needs normalization to 39.00
  line 20 [title_html] 商品名称: title '<b>Canvas   Tote Bag</b>' contains HTML tags
  line 20 [title_spacing] 商品名称: title '<b>Canvas   Tote Bag</b>' has extra spaces
  line 21 [required_missing] SKU: SKU is blank
  line 21 [required_missing] 商品名称: product title is blank
issues total: 51
by type: category_inconsistent=7, description_html=2, duplicate_row=1, duplicate_sku=2, image_url_broken=3, inventory_missing=1, inventory_negative=1, inventory_non_numeric=2, option_name_inconsistent=7, option_value_case=3, option_value_spacing=3, option_value_unit=1, price_currency=1, price_format=9, price_missing=1, required_missing=2, title_html=3, title_spacing=2

```

### 清理后：cleaned-shopify.csv

```text
== cleaned-shopify.csv (shopify) ==
data rows: 18, products: 7
  line 7 [required_missing] Variant SKU: SKU is blank (pending client confirmation)
  line 9 [price_missing] Variant Price: price is blank (cannot be guessed)
  line 14 [price_missing] Variant Price: price is blank (cannot be guessed)
issues total: 3
by type: price_missing=2, required_missing=1

```
