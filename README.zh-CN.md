# 小红书笔记搜索 API 与收藏分析

[English](README.en.md) · [OneFeedAPI](README.md)

[Export sample.json to CSV in Chrome · 离线导出表格](https://github.com/onefeedapi/social-data-exporter)

搜露营装备时，先按收藏量筛选笔记，再看收藏和点赞。样例帐篷清单有 80 个赞和 32 次收藏，每百赞对应 40 次收藏。收藏数缺失时不要补零。

<!-- task-install -->

## 置顶笔记会影响近期样本吗？

[查看技能说明](https://github.com/onefeedapi/skills/tree/main/rednote-pinned-audit)

```sh
npx skills add onefeedapi/skills --skill rednote-pinned-audit
```

只看已有笔记。置顶 A 发布于去年，B、C 发布于本周。保留置顶标记，近期样本仅计算 B、C。

<details>
<summary>其他任务，按需选择一条命令</summary>

[小红书蒲公英种草热门笔记选题](https://github.com/onefeedapi/skills/tree/main/rednote-seeding-board)

`npx skills add onefeedapi/skills --skill rednote-seeding-board`

[小红书与抖音搜索联想对照](https://github.com/onefeedapi/skills/tree/main/rednote-douyin-intent)

`npx skills add onefeedapi/skills --skill rednote-douyin-intent`

[话题重叠度与新增素材](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap)

`npx skills add onefeedapi/creator-desk --skill hashtag-overlap`

[爆款选题证据核验](https://github.com/onefeedapi/creator-desk/tree/main/pitch-evidence)

`npx skills add onefeedapi/creator-desk --skill pitch-evidence`

</details>

<!-- /task-install -->

## 示例与结果核对

在仓库根目录运行。
```sh
python3 report.py
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "01",
  "title": "帐篷清单",
  "metrics": {
    "likes": 80,
    "favorites": 32
  }
}
```
脚本计算结果节选
```json
{
  "note": "01",
  "title": "帐篷清单",
  "saves_per_100_likes": 40.0
}
```

## 相关接口与参数

- [小红书笔记搜索](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=guide_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=guide_zh)
