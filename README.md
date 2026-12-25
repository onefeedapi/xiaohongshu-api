# 小红书笔记搜索 API 与收藏分析 · Search Xiaohongshu (RedNote) notes and compare saves

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[Export sample.json to CSV in Chrome · 离线导出表格](https://github.com/onefeedapi/social-data-exporter)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=readme_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=readme_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=readme_en)

Rank notes by saves per 100 likes. 按每百赞收藏数排序，点赞为零或收藏数缺失时保留空值。这个指标不能代替曝光转化率。

[中文接口说明](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api) · [API reference](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api)

<!-- task-install -->

## 置顶笔记会影响近期样本吗？ · Separate pinned posts from recent work

[查看技能说明 · Review instructions](https://github.com/onefeedapi/skills/tree/main/rednote-pinned-audit)

```sh
npx skills add onefeedapi/skills --skill rednote-pinned-audit
```

只看已有笔记。置顶 A 发布于去年，B、C 发布于本周。保留置顶标记，近期样本仅计算 B、C。

A pinned post dates from last year. B and C appeared this week. Keep A in the profile audit and use only B and C for the weekly sample.

<details>
<summary>其他任务 · Choose one command</summary>

[小红书蒲公英种草热门笔记选题 · rednote-seeding-board](https://github.com/onefeedapi/skills/tree/main/rednote-seeding-board)

`npx skills add onefeedapi/skills --skill rednote-seeding-board`

[小红书与抖音搜索联想对照 · rednote-douyin-intent](https://github.com/onefeedapi/skills/tree/main/rednote-douyin-intent)

`npx skills add onefeedapi/skills --skill rednote-douyin-intent`

[话题重叠度与新增素材 · hashtag-overlap](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap)

`npx skills add onefeedapi/creator-desk --skill hashtag-overlap`

[爆款选题证据核验 · pitch-evidence](https://github.com/onefeedapi/creator-desk/tree/main/pitch-evidence)

`npx skills add onefeedapi/creator-desk --skill pitch-evidence`

</details>

<!-- /task-install -->

## 从小红书笔记搜索到选样 · Choose a RedNote sample

要分析读者疑问，先按评论数找候选笔记。核对主题后只选一篇，把公开链接交给[评论导出脚本](https://github.com/onefeedapi/xiaohongshu-comment-export)。记录搜索时间和排序方式，避免把高互动样本当成整个品类。

For a discussion sample, sort by comments, inspect relevance and select one note. Searching and fetching comments are separate billable operations.

API 参数示例 · Example parameters for `xiaohongshu.notes.search`

```json
{
  "query": "手冲咖啡",
  "sort": "most_comments"
}
```

[操作说明 · Guide](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=readme)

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

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。失败请求不扣费，成功返回空列表可能计费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Successful empty pages may use credits. Failed requests are free. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[小红书笔记搜索与收藏表现](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=field_note)**

研究收藏意愿时先固定排序，再比较同页笔记。按最多收藏筛出的样本会偏向收藏量高的内容。

Record the sort mode alongside each export to make selection bias visible.

## [小红书笔记搜索](https://onefeedapi.com/zh/guides/xiaohongshu-search-export-notes/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=rednote-note-research) · [RedNote note search](https://onefeedapi.com/guides/xiaohongshu-search-export-notes/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=rednote-note-research)

示例 · 第一页有 A、B，第二页有 B、C。只把 C 计入第二页新增，B 保留两次出现的位置，方便回查排序。

Example · With pages [A, B] and [B, C], only C is new on page two. Keep both positions for B if you track ranking.

[查看技能 · Review skill](https://github.com/onefeedapi/skills/tree/main/rednote-note-research/SKILL.md)

`npx skills add onefeedapi/skills --skill rednote-note-research`

[在 Apify 预览费用 · Preview costs on Apify](https://apify.com/onefeedapi/xiaohongshu-note-search)
