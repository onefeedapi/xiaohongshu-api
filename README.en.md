# Search Xiaohongshu (RedNote) notes and compare saves

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Start a camping gear review by searching for frequently saved notes. The tent checklist has 32 saves and 80 likes, or 40 saves per 100 likes. Keep missing saves blank so incomplete notes do not look unpopular.

<!-- task-install -->

## Separate pinned posts from recent work

[Review instructions](https://github.com/onefeedapi/skills/tree/main/rednote-pinned-audit)

```sh
npx skills add onefeedapi/skills --skill rednote-pinned-audit
```

A pinned post dates from last year. B and C appeared this week. Keep A in the profile audit and use only B and C for the weekly sample.

<details>
<summary>Other tasks — choose one command</summary>

[rednote-seeding-board](https://github.com/onefeedapi/skills/tree/main/rednote-seeding-board)

`npx skills add onefeedapi/skills --skill rednote-seeding-board`

[rednote-douyin-intent](https://github.com/onefeedapi/skills/tree/main/rednote-douyin-intent)

`npx skills add onefeedapi/skills --skill rednote-douyin-intent`

[hashtag-overlap](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap)

`npx skills add onefeedapi/creator-desk --skill hashtag-overlap`

[pitch-evidence](https://github.com/onefeedapi/creator-desk/tree/main/pitch-evidence)

`npx skills add onefeedapi/creator-desk --skill pitch-evidence`

</details>

<!-- /task-install -->

## Try the example and check the result

Run from the repository root.
```sh
python3 report.py
```
First record from the [input fixture](sample.json).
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
Computed report excerpt
```json
{
  "note": "01",
  "title": "帐篷清单",
  "saves_per_100_likes": 40.0
}
```

## Endpoint reference

- [Xiaohongshu note search](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=guide_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-api&utm_content=guide_en)
