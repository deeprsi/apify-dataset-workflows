# 检查 CSV 重复项，按 SKU 对比价格

[英文主页](../README.md) · [下载查重工具](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html) · [下载比价工具](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/compare-prices.html) · [查看 n8n 工作流](../workflows/compare-sku-prices.json)

**[直接预览两份库存表如何合并](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/merge-inventory-csv-by-sku)** · [查看虚构输入](../samples/merge-inventory-csv-by-sku.json)

目录里 A1 的价格是 99，仓库里同一货号的价格是 109、库存是 4。合并后保留目录价 99，补入库存 4，把两个价格都记进 **ISSUES** 供核查。四行合成三条商品记录。预览免费，运行我们维护的付费工具时，这份示例按当前价格收取 0.0015 美元。无需先下载文件或配置 n8n。

## 找出两次 Google Maps 导出里哪些门店只出现在第二份表

打开[免费离线查重工具](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html)，选择 **Places**，按 `placeId` 匹配。四行里共有三家店。

| 筛选 | 门店编号 | 核对结果 |
| --- | --- | --- |
| In both | sample-n1 | 两份表的第一行是同一家面包店。 |
| A only | sample-n2 | 只在 A 表出现。店名相同，分店编号不同。 |
| B only | sample-c1 | 只在 B 表第二行出现的书店。 |

换用自己的文件时，把早期导出放在 A，近期导出放在 B。点击 **Read columns**，选择 `placeId`，先检查 **Missing keys**。B 表独有只说明 A 表的完整编号中没找到它，不能据此判定新开业。若某个编号只在 B 表内重复两次，**Duplicates** 和 **B only** 都能找到它。

需要合并两份表、核对评分冲突时，可以[免费预览带评分的样例](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id)。运行我们维护的付费工具时，三条输出合计 0.0015 美元，只关注一个新增编号也会按三条计费。多次导出的场景见 [n8n 累计历史示例](unseen-map-places.md)。

## 在合并前找出会被误合并的行

1. 在浏览器里打开下载的 [check-csv-keys.html](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html)，选 **Reviews**。五行里有三条不同的评论，一行重复，一行缺评论编号。点 **Try placeId** 会把同一家店的三条评论都归进一组。切回地点和评论编号两列，就能保留三条。
2. 点 **Clear files** 后打开或粘贴一至两份 CSV，点 **Read columns**，选择一列或多列。**Duplicates** 显示重复组，**Missing keys** 定位匹配列不完整的记录。
3. **Download row numbers** 下载当前筛选的所有页，只包含组号、状态、文件代号和数据行号。表头之后从第 1 行开始数。先检查原始记录再决定合并。

这个工具免费，断网也能使用。每份 UTF-8 逗号分隔文件上限为 1 MB、1 万行数据、100 列。匹配时去掉两端空格，区分大小写，保留前导零。下方只估算相同输入在通用设置下的费用，不会上传文件或启动付费任务。

如果要核对商家回复日期，可以打开我们维护的[付费评论对比示例](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-google-maps-reviews-owner-replies)。示例额外提供了上次的两条记录。运行输出三行，按当前价格合计 0.0015 美元。r1 多了回复日期，r2 未变，r3 为本次新增。缺少评论编号的行在 **ISSUES** 里。两次导出的字段也要一致，漏导日期会造成误判。示例不会抓取评论或代商家回复。

## 在本机免费对比

下载 HTML 文件后用浏览器打开，无需注册。工具在本地处理 CSV，文件内容不会上传。初始示例里 A1 从 105 降到 99，B2 保持 25，C3 是新增商品。点击 **Changed**，结果里就只剩 A1。

1. 点 **Clear** 清空示例，左侧选旧 CSV，右侧选新 CSV。也可以直接粘贴带表头的文本。
2. 在 **Match by** 填唯一标识列，在 **Compare** 填价格列。列名区分大小写。
3. 点 **Compare files**，按状态筛选，再点 **Download view** 导出当前筛选结果的所有页。

每份 UTF-8 CSV 上限为 1 MB、1 万行数据、100 列。每个标识在同一份文件里只能出现一次。去掉两端空格后按文本比较，9 和 9.00 算作不同。请确认规格、单位和币种一致。旧表里有、新表里没有的条目需要人工核对，可能只是这次采集不全。

## 用 n8n 对比两次 Apify 抓取

[导入说明与常见问题](n8n.md) · [直接在 Apify 查看示例](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-product-prices-by-sku)

在 n8n 中选择 **Import from URL**，粘贴下方地址。

```text
https://raw.githubusercontent.com/deeprsi/apify-dataset-workflows/main/workflows/compare-sku-prices.json
```

在 **Compare on Apify** 节点选择自己的 Bearer Auth 凭据。令牌只填在 n8n 的凭据管理里。手动运行后，最后一步只保留新旧价格都存在、价格发生变化且没有合并冲突的商品。接入真实数据时，把示例输入改为本次数据集 ID、上次数据集 ID 和匹配列，具体写法见[说明](n8n.md#compare-real-completed-runs)。

此工作流调用我们维护的[付费 Apify 工具](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff)，数据会发送到 Apify。每 1,000 条去重后输出收费 0.50 美元，未变化的输出也计费。示例输出 3 条，费用为 0.0015 美元，之后才由 n8n 筛成 1 条。模板单次调用上限设为 0.01 美元，按当前价格最多 20 条输出。运行前请核对平台实时定价及 n8n 自身费用。

公开反馈时请只用虚构样例，不要贴真实数据、私有数据集 ID、令牌或运行日志。

## 区分 Amazon 降价、换币种和换规格

如果导出的价格长得像 `{"value":99,"currency":"USD"}`，可用[第二份工作流](../workflows/compare-amazon-offers.json)和[导入说明](amazon-price-drops.md)。请确保两个数据集来自同一站点，且每个子 ASIN 对应一个可比的报价。它会把币种、商品链接或已提供的规格字段发生变化、价格缺失、数据冲突等记录送入复核分支。示例输出 10 条，按当前定价为 0.005 美元。预计 1 条可比降价、6 条待复核。其余 3 条分别为新增、未变和涨价。工作流不会采集 Amazon 页面或自动发送通知。

## 合并清单时怎样选匹配列

如果数据已经在 Apify 中，可以直接打开[控制台中的工具](https://console.apify.com/actors/GeC5XKcBOjhf1NbHO)，从空白输入开始，关闭演示，选择已完成的输出数据集。把 **Match by** 改为对应的列名。门店示例要用 `placeId`，保留默认的 `id` 会导致四行全部被拒绝。运行后请看 **SUMMARY** 和 **ISSUES**，确认没有漏行再使用结果。

在 [Apify 集成表单](merge-exports.md#input-for-an-apify-integration)里，上游数据集变量会预填。每次触发都可能收费，需单独检查预算。直接运行和 Apify 集成都不沿用 n8n 模板的 0.01 美元上限。示例用模拟数据集 ID 做了本地验证。

[合并操作指南](merge-exports.md)还包括库存、门店和招聘信息的例子。合并库存时，先把不同文件的货号列对齐。合并地图结果时，优先使用稳定的地点 ID，别把同名分店合并。合并同一招聘平台的导出时，示例把公司、岗位编号和城市合起来匹配，并分别保留职位页和申请网址。不同平台的岗位编号可能重复，跨平台比较前请先核对来源。

## 跨多批导出找出以前没见过的门店

[门店工作流](../workflows/unseen-map-places.json)和[两轮验证指南](unseen-map-places.md)用累计地点 ID 作为历史清单。样例里 6 行数据合成 4 个地点，第一轮有 1 家从未见过的分店和 1 条评分冲突。检查无误后，把 proposedHistory 复制到下一轮的 previous，原样重跑，新增变为 0，冲突仍留待复核。之前见过、本次没抓到的门店不会被移出历史。

每轮示例的 Actor 费用为 0.002 美元，已知门店和冲突记录也计入输出。工作流不会自行写入历史或联系商家。未见过某个地点 ID 不能推出这家店刚开业，处理已有导出也无法退回上游采集费用。
