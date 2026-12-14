# Xiaohongshu API · 小红书收藏分析

Rank notes by saves per 100 likes. 按每百赞收藏数排序，点赞为零或收藏数缺失时保留空值。这个指标不能代替曝光转化率。

[中文接口说明](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api) · [API reference](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api) · [Console](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api)

## 本地运行 · Offline demo

Python 3.9+ · No key or installation required. All demo records are synthetic.

```sh
git clone https://github.com/onefeedapi/xiaohongshu-api.git
cd xiaohongshu-api
python3 report.py
python3 -m unittest
```

<details><summary>示例输出 · Sample output</summary>

```json
{
  "source": "demo",
  "items_received": 2,
  "report": [
    {
      "note": "01",
      "title": "帐篷清单",
      "saves_per_100_likes": 40.0
    },
    {
      "note": "02",
      "title": "营地随拍",
      "saves_per_100_likes": null
    }
  ],
  "has_more": false,
  "billing": null
}
```
</details>

Use `python3 report.py --input private/page.json` to analyze a saved OneFeedAPI page locally. Keep customer data outside version control. Missing values remain unknown.

## 实时查询 · One paid page

`GET /v1/xiaohongshu/notes/search` · `xiaohongshu.notes.search`

```json
{
  "query": "露营装备",
  "sort": "most_favorites"
}
```

Install the [Python SDK](https://github.com/onefeedapi/onefeedapi-python) and set ONEFEED_API_KEY in your local secret manager. Check [current pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api) first. Replace the example input with a public search term.

```sh
python3 -m pip install onefeedapi
python3 report.py --live "露营装备" --max-price 0.02
```

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。空结果或部分异常也可能收费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Empty pages and some errors can incur charges. Check the receipt before running again. Never share credentials or raw customer records in issues.
