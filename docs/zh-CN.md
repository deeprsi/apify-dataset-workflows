# 按 SKU 对比两份 CSV，找出真正变价的商品

[英文主页](../README.md) · [下载免费离线工具](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/compare-prices.html) · [查看 n8n 工作流](../workflows/compare-sku-prices.json)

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
