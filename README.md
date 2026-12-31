# 小红书数据 API · 小红书数据采集接口（Xiaohongshu / RedNote API）：笔记搜索、评论、博主、蒲公英报价

简体中文 | [English](README.en.md)

用代码或 AI 取小红书的公开数据：按关键词搜笔记，读全文、图片和评论，取博主资料和全部笔记，查蒲公英达人报价、粉丝画像和关键词搜索指数。42 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-xiaohongshu-api) Key 都能调，按次付费，$0.015 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 6 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-xiaohongshu-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-xiaohongshu-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜笔记，可按最新、最热排序 | [`xiaohongshu.notes.search`](https://dataxapi.com/zh/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/xiaohongshu-search-export-notes.md) |
| 批量导出一篇笔记的评论 | [`xiaohongshu.notes.comments.list`](https://dataxapi.com/zh/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/xiaohongshu-note-comments.md) |
| 给链接，读一篇笔记的全文和互动数 | [`xiaohongshu.notes.get`](https://dataxapi.com/zh/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/xiaohongshu-api-python.md) |
| 导出一个博主的全部笔记 | [`xiaohongshu.users.notes.list`](https://dataxapi.com/zh/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | $0.02 一次 |  |
| 查蒲公英博主的报价和数据 | [`xiaohongshu.pgy.creators.get`](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | $0.04 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/creator-rates-xingtu-pgy.md) |
| 查关键词的搜索指数走势 | [`xiaohongshu.pgy.keywords.history`](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | $0.04 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/xiaohongshu-pgy-keywords.md) |
| 视频笔记转文字 | [`xiaohongshu.videos.transcript.get`](https://dataxapi.com/zh/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | $0.02 一次，另按视频每分钟 $0.0038 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/video-to-text-xiaohongshu-bilibili-douyin.md) |
| 取今天的热点话题 | [`xiaohongshu.trends.list`](https://dataxapi.com/zh/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/hot-lists-to-one-table.md) |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-xiaohongshu-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 搜小红书上最近关于露营装备的笔记，按点赞列出前 10 篇，再读第一篇的评论，总结大家在问什么

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [小红书评论导出](https://dataxapi.com/zh/tools/xiaohongshu-comment-export/?ref=gh-xiaohongshu-api)：前 20 条
- [小红书博主笔记导出](https://dataxapi.com/zh/tools/xiaohongshu-creator-notes-export/?ref=gh-xiaohongshu-api)：最新 20 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-xiaohongshu-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-xiaohongshu-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# 小红书笔记搜索：$0.02 一次
curl -G "https://api.dataxapi.com/v1/xiaohongshu/notes/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.xiaohongshu.notes.search(query="咖啡")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 咖啡` |

## 同一品牌在抖音和小红书有哪些新帖值得点开？

2026-12-26 用 DataXAPI 搜同一个品牌词“瑞幸咖啡”，限定近一周、最新在前。抖音 `douyin.videos.search` 和小红书 `xiaohongshu.notes.search` 各 1 页、各 $0.02，按平台和作品编号去重后得到 6 条视频、20 篇笔记。时间、赞评和原链同表显示，实扣 $0.04，每次最多 $0.04。

各平台内按赞与评论之和排序，先点开前两条核对是不是在谈这家品牌。这里只展示各两行，原链已遮掉。数据只在终端显示，不保存笔记。

| 来源 | 发布时间 UTC | 赞 | 评论 | 原链 |
| --- | --- | --- | --- | --- |
| 抖音 | 12-25 08:22 | 532 | 53 | A |
| 抖音 | 12-25 09:01 | 9 | 2 | B |
| 小红书 | 12-26 01:52 | 9 | 8 | C |
| 小红书 | 12-25 23:05 | 7 | 0 | D |

准备 Python 3.9+，设置环境变量 `DATAXAPI_API_KEY`。首次执行 `git clone https://github.com/data-x-api/douyin-api.git`，进入 `douyin-api` 目录。去掉 `--yes` 只看预算。

换成你的品牌词，下周自己重跑同一命令。每次都是近七天的一页抽样，可能与上次重叠。需要计算全网声量或平台份额时不适用。

`python3 examples/brand_week.py "瑞幸咖啡" --yes`

可以直接问 AI “用 DataXAPI 在抖音、小红书各搜一页这个品牌近一周的新帖，按平台和编号去重，按赞评之和列出各自最值得点开的两条，带时间和原链。不要存笔记，最多 $0.04。”

## 真实返回长什么样

2026-12-25 真跑的一次小红书笔记搜索（`xiaohongshu.notes.search`，`query=露营装备`、`sort=popular`），返回 18 条，花了 $0.02。其中几条：

| 内容 | 发布 | 点赞 | 评论 | 收藏 | 分享 |
|---|---|---:|---:|---:|---:|
| 女生雨天一个人电车&车尾帐露营⛺ | 2026-10-30 | 3507 | 62 | 1560 | 140 |
| 露营新手收藏✅一篇看懂7种热门帐篷 | 2026-11-26 | 2290 | 13 | 1941 | 86 |
| 99%新手绕不过的UL超轻徒步露营⛺️装备推荐 | 2023-06-27 | 2013 | 139 | 1993 | 118 |
| 露营野炊装备清单（最全版） | 2026-09-04 | 1871 | 38 | 2058 | 730 |
| 春天就要去露营⛺️烧烤 | 2026-04-20 | 1513 | 406 | 905 | 292 |

每条带的字段：`id`、`url`、`type`、`title`、`text`、`published_at`、`author.id`、`author.username`、`author.name`、`author.avatar_url`、`metrics.likes`、`metrics.comments`、`metrics.shares`、`metrics.favorites`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 42 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 笔记 | [小红书笔记搜索](https://dataxapi.com/zh/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书笔记：标题、正文、作者、互动数、图片，链接带访问令牌可直接打开；标明哪条是报备过的品牌合作笔记。可按综合、最新、最多点赞、最多评论、最多收藏排，可只要视频或图文笔记、只要一天、一周或半年内发布的。 | $0.02 一次 | `xiaohongshu.notes.search` |
| 笔记 | [小红书笔记详情](https://dataxapi.com/zh/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一篇小红书笔记：标题、正文、作者、互动数、图片，以及是不是报备过的品牌合作笔记。 | $0.02 一次 | `xiaohongshu.notes.get` |
| 笔记 | [小红书笔记评论](https://dataxapi.com/zh/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一页小红书一级评论，按时间从新到旧，也可按最热：正文、评论者、点赞数、回复数、发布时间。 | $0.02 一次 | `xiaohongshu.notes.comments.list` |
| 笔记 | [小红书无水印原图和实况图下载地址](https://dataxapi.com/zh/apis/xiaohongshu/notes/media/get/?ref=gh-xiaohongshu-api) | 给一篇小红书图文笔记的编号、链接或分享文字，返回每张图片的无水印原图地址（平台保存的最大尺寸，带宽高和格式），实况图另给那段视频的地址；地址不用带请求头，过期了再调一次即可。只用于图文笔记，视频笔记用 xiaohongshu.videos.media.get。 | $0.02 一次 | `xiaohongshu.notes.media.get` |
| 笔记 | [小红书低粉黑马爆文榜](https://dataxapi.com/zh/apis/xiaohongshu/notes/breakout/list/?ref=gh-xiaohongshu-api) | 按类目和榜日取最多 50 篇低粉高互动笔记，带作者粉丝数、总互动、点赞和收藏展示值，可查昨天及历史榜。每日 18:00 更新昨日榜单，支持近 30 天（北京时间）。 | $0.015 一次 | `xiaohongshu.notes.breakout.list` |
| 账号 | [小红书用户笔记](https://dataxapi.com/zh/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取一页该账号发布的小红书笔记：标题、正文、互动数、图片、是否置顶。 | $0.02 一次 | `xiaohongshu.users.notes.list` |
| 账号 | [小红书用户资料](https://dataxapi.com/zh/apis/xiaohongshu/users/get/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取小红书账号资料：昵称、小红书号、简介、粉丝数、关注数、笔记数、是否认证，以及主页显示的性别和自填地区。 | $0.02 一次 | `xiaohongshu.users.get` |
| 账号 | [小红书用户搜索](https://dataxapi.com/zh/apis/xiaohongshu/users/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书账号：用户编号、小红书号、昵称、头像、是否认证。 | $0.02 一次 | `xiaohongshu.users.search` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英关键词逐日搜索指数](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | 按一个关键词取它在小红书上最近约三个月逐日的搜索指数（蒲公英），并带每天和这个词有关的笔记数、曝光数、阅读数和互动数。时间范围由平台定，不能选；搜索指数是平台算出的指数，不是搜索次数；日期是中国时间（UTC+8）的自然日。 | $0.04 一次 | `xiaohongshu.pgy.keywords.history` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英关联词](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/related/?ref=gh-xiaohongshu-api) | 按一个关键词取小红书用户搜它之前和之后还会搜的词（蒲公英），各带相关度名次、搜索指数、相关笔记数和阅读数，用来拓词选题。搜索指数是平台算出的指数，不是搜索次数；平台不给数的词，这几项为 null。 | $0.04 一次 | `xiaohongshu.pgy.keywords.related` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主详情](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主在蒲公英上的资料：昵称、小红书号、所在地、内容类目、粉丝数，完整档另有图文和视频报价、最低报价、接不接图文和视频合作、商业笔记数和近 30 天合作笔记数、阅读和互动中位数、性别、内容特征和人设标签、合作过的行业、签约机构（MCN）、获赞与收藏。 | $0.04 一次 | `xiaohongshu.pgy.creators.get` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主搜索](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/search/?ref=gh-xiaohongshu-api) | 按搜索词找蒲公英上的小红书博主（按博主写的内容匹配）：博主编号、昵称、小红书号、所在地、内容类目、粉丝数，完整档另有图文和视频报价、阅读和互动中位数。也可以按蒲公英找博主的筛选条件找，或和搜索词一起用：粉丝数、报价、预估 CPM、日常和合作笔记的阅读与互动中位数、主做图文或视频、博主类目、擅长内容、人设、所在地、性别、粉丝性别和年龄、近期合作行业，可剔除低活跃和掉粉的；按粉丝数、报价、阅读、互动、外溢进店、阅读单价、回复率、涨粉、完播率等排序。一次搜索最多翻到前 5000 位。其他蒲公英接口要的博主编号从这里取。 | $0.04 一次 | `xiaohongshu.pgy.creators.search` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主粉丝画像](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/audience/get/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主的粉丝画像：性别、年龄、省份、城市、兴趣、设备各段的占比，和数据是哪一天的。 | $0.04 一次 | `xiaohongshu.pgy.creators.audience.get` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主数据表现](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主近 30 天或 90 天日常笔记或合作笔记的数据表现：笔记数和视频笔记数，曝光、阅读、互动、涨粉的中位数，互动率，完播率，点赞过百和过千的笔记占比，和超过了多少同类博主；曝光和阅读来自发现页、搜索、关注页等入口的占比。完整档另有逐篇笔记的曝光、阅读、互动和比中位数高出多少，以及长效笔记（约半年前发布的笔记）近期和长效阅读的数和来源。 | $0.04 一次 | `xiaohongshu.pgy.creators.metrics` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主笔记](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/notes/list/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取一页这位小红书博主的笔记（蒲公英的“笔记案例”），带蒲公英给的数据：阅读数、点赞数、收藏数、外溢进店人数、是否商业合作和合作品牌、是否带过付费推广流量。可只看合作笔记、跨域合作笔记、图文或视频，按最新、阅读最多或互动最多排，按内容特征或类目筛，阅读数可只算自然流量。 | $0.04 一次 | `xiaohongshu.pgy.creators.notes.list` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主粉丝趋势](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/followers/history/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主最近 30 天或 60 天每天的粉丝数，以及这段时间净增多少、涨了百分之几。看博主有没有在涨粉、有没有突然掉粉或刷粉。 | $0.04 一次 | `xiaohongshu.pgy.creators.followers.history` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英相似博主](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/related/?ref=gh-xiaohongshu-api) | 给一个蒲公英博主编号，取蒲公英推荐的和他相似的小红书博主：博主编号、昵称、小红书号、所在地、内容类目、粉丝数，完整档另有报价和阅读、互动中位数。一次 4 位（蒲公英一页就 4 位），通常共几位到几十位，可以翻页。 | $0.04 一次 | `xiaohongshu.pgy.creators.related` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英内容广场热门笔记](https://dataxapi.com/zh/apis/xiaohongshu/pgy/notes/trending/?ref=gh-xiaohongshu-api) | 取蒲公英内容广场的热门笔记榜：小红书热门、产品种草、电商推广、蒲公英合作等 8 个榜，看整榜或只看和某个词有关的，近 3、7、14、30 天，可只要图文或视频。每条有标题、发布时间、阅读、点赞、收藏、评论、图片，和博主的编号、昵称、粉丝数。不用给编号，适合找爆款和选题。 | $0.04 一次 | `xiaohongshu.pgy.notes.trending` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主合作成本和数据概览](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/costs/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主的合作成本：图文和视频的预估 CPM、预估互动单价、预估阅读单价、预估外溢进店单价，每项都带优于多少同行；还有单篇笔记曝光、阅读、互动、外溢进店的中位数，近 30 天粉丝增长率和发布笔记数，邀约 48 小时回复率和“好联系”标记，近 7 天活跃天数和“活跃”标记，蒲公英标的优势，内容类型占比和合作过的行业。可看日常笔记或合作笔记两种口径。 | $0.04 一次 | `xiaohongshu.pgy.creators.costs.metrics` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主粉丝概览](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/followers/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主粉丝的质量：粉丝数和近 30 天净增，活跃粉丝、互动粉丝、阅读粉丝、购买粉丝各有多少、占全部粉丝的比例，和超过了多少同类博主。看粉丝是不是真的在看、在买。 | $0.04 一次 | `xiaohongshu.pgy.creators.followers.metrics` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英博主核心数据趋势](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/costs/history/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主最近 30 天或 90 天每天的核心数据：CPM、CPE（互动单价）、CPV（阅读单价）、外溢进店单价，和单篇笔记曝光、阅读、互动、外溢进店人数的中位数，以及整段的汇总。可看日常笔记或合作笔记两种口径，看博主的投放性价比是在变好还是变差。 | $0.04 一次 | `xiaohongshu.pgy.creators.costs.history` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英笔记数据](https://dataxapi.com/zh/apis/xiaohongshu/pgy/notes/get/?ref=gh-xiaohongshu-api) | 按笔记编号取蒲公英给品牌看的这篇小红书笔记的数据：曝光、阅读、点赞、收藏、评论、分享、带来的涨粉，报备的合作品牌，品牌组件（评论区、正文、底部）的点击率档位，以及标题、正文、图片、发布时间和博主编号。合作笔记结案、核对博主交付用。蒲公英只给自己博主的笔记数据，取不到数据的笔记（如品牌自己发的）返回 404。 | $0.04 一次 | `xiaohongshu.pgy.notes.get` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英内容广场搜索](https://dataxapi.com/zh/apis/xiaohongshu/pgy/posts/search/?ref=gh-xiaohongshu-api) | 按关键词搜蒲公英内容广场的笔记：标题、类型、发布日期、阅读量和收藏量，看什么内容正在跑量。 | $0.035 一次 | `xiaohongshu.pgy.posts.search` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英关键词大盘](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/metrics/?ref=gh-xiaohongshu-api) | 查一个词的搜索指数、搜索人数、笔记数、总曝光与阅读，30 天环比直接读百分数，标签描述合作博主的内容类目和人设。 | $0.045 一次 | `xiaohongshu.pgy.keywords.metrics` |
| 蒲公英（达人和关键词指数） | [小红书蒲公英直播买手搜索](https://dataxapi.com/zh/apis/xiaohongshu/pgy/live_creators/search/?ref=gh-xiaohongshu-api) | 按昵称找直播买手，返回达人编号、品类、开播计划、预约与选品进度、佣金要求和销售档位，每页最多 20 人，游标最多续至第 250 页。 | $0.045 一次 | `xiaohongshu.pgy.live_creators.search` |
| 热榜和趋势 | [小红书热点](https://dataxapi.com/zh/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | 取小红书创作灵感里的热点话题：名称和平台给的热度值。 | $0.02 一次 | `xiaohongshu.trends.list` |
| 商城商品 | [小红书商品搜索](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书商城的商品：标题、现价和原价（人民币）、已售件数、图片、店铺。看到的是 App 海外地区版本的商城（地区每次可能不同），促销和能不能买可能和国内用户看到的不一样。 | $0.02 一次 | `xiaohongshu.shop.products.search` |
| 商城商品 | [小红书商品详情](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/get/?ref=gh-xiaohongshu-api) | 按商品编号取小红书商城的一件商品：标题、现价和原价（人民币）、图片、评分、评价数、店铺。看到的是 App 海外地区版本的商品页（地区每次可能不同），促销和能不能买可能和国内用户看到的不一样。 | $0.02 一次 | `xiaohongshu.shop.products.get` |
| 商城商品 | [小红书商品评价](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/reviews/list/?ref=gh-xiaohongshu-api) | 按商品编号取小红书商城这件商品排在最前的一页买家评价：正文、评分、买的规格、晒图、点赞数。 | $0.02 一次 | `xiaohongshu.shop.products.reviews.list` |
| 商城商品 | [小红书店铺详情](https://dataxapi.com/zh/apis/xiaohongshu/shop/sellers/get/?ref=gh-xiaohongshu-api) | 用商城商品搜索或详情里的 shop.id 查店名、累计售出件数、粉丝和评分，按店计费。 | $0.045 一次 | `xiaohongshu.shop.sellers.get` |
| 商城商品 | [小红书店铺在售商品](https://dataxapi.com/zh/apis/xiaohongshu/shop/sellers/products/list/?ref=gh-xiaohongshu-api) | 按店铺编号取一页商品，分开给商品组和规格号、原展示价、券后展示价及销量，按综合排序，续页沿用同一店号和游标。 | $0.045 一次 | `xiaohongshu.shop.sellers.products.list` |
| 视频 | [小红书视频笔记详情（视频地址和字幕）](https://dataxapi.com/zh/apis/xiaohongshu/videos/get/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一篇小红书视频笔记：标题、正文、作者、互动数，加上视频文件地址、时长、封面、平台生成的中文字幕（SRT，可当文字稿），以及是不是报备过的品牌合作笔记。只用于视频笔记；图文笔记用笔记详情。 | $0.02 一次 | `xiaohongshu.videos.get` |
| 视频 | [小红书视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | 给一篇小红书视频笔记的链接、分享文案或编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同标题、作者和时长；平台给视频生成了字幕的直接用字幕，没有的识别语音，可以区分说话人。每次收费，识别语音的另按视频分钟数收，用平台字幕的不另收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.02 一次，另按视频每分钟 $0.0038 | `xiaohongshu.videos.transcript.get` |
| 视频 | [小红书无水印视频下载地址（各档清晰度和字幕）](https://dataxapi.com/zh/apis/xiaohongshu/videos/media/get/?ref=gh-xiaohongshu-api) | 给一篇小红书视频笔记的编号、链接或分享文字，返回无水印视频的全部文件地址：每种编码（H.264、H.265 等）的每档清晰度，带宽高、码率和大小，另有备用地址，以及封面和平台生成的字幕文件（SRT，按语言给）；地址不用带请求头，取不到了再调一次即可。只用于视频笔记，图文笔记用 xiaohongshu.notes.media.get。 | $0.02 一次 | `xiaohongshu.videos.media.get` |
| 图片 | [小红书图片搜索](https://dataxapi.com/zh/apis/xiaohongshu/images/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书图片，每条是一张图片和它所在的笔记：图片地址、笔记的标题、正文、作者、点赞、评论、收藏、分享数。分享数在这里给不了（总是 0，不交付），要看分享数请用笔记详情 xiaohongshu.notes.get。 | $0.02 一次 | `xiaohongshu.images.search` |
| 评论 | [小红书评论回复](https://dataxapi.com/zh/apis/xiaohongshu/comments/replies/list/?ref=gh-xiaohongshu-api) | 按评论编号和它所在的笔记编号取一页回复：正文、回复者、点赞数、发布时间、回复的是哪一条。 | $0.02 一次 | `xiaohongshu.comments.replies.list` |
| 话题 | [小红书话题笔记](https://dataxapi.com/zh/apis/xiaohongshu/topics/notes/list/?ref=gh-xiaohongshu-api) | 按话题页编号取该话题下的热门笔记：标题、正文、作者、互动数、图片、话题标签。 | $0.02 一次 | `xiaohongshu.topics.notes.list` |
| 话题 | [小红书话题详情](https://dataxapi.com/zh/apis/xiaohongshu/topics/get/?ref=gh-xiaohongshu-api) | 按话题页编号取一个小红书话题：名称、简介、浏览数、讨论数、分享链接。 | $0.02 一次 | `xiaohongshu.topics.get` |
| 关键词 | [小红书搜索框联想词](https://dataxapi.com/zh/apis/xiaohongshu/keywords/related/?ref=gh-xiaohongshu-api) | 按关键词取小红书搜索框里输入这个词时给的联想词（下拉补全），按小红书列出的顺序排，一次约 10 个。只有词和名次，没有指数。 | $0.02 一次 | `xiaohongshu.keywords.related` |
| 点点 AI 回答（接口） | [小红书点点网页版回答](https://dataxapi.com/zh/apis/xiaohongshu/diandian/get/?ref=gh-xiaohongshu-api) | 把问题发给网页版小红书点点，取回回答全文和它引用的小红书笔记。官方分享链接拿到才给。 | $0.12684 一次 | `xiaohongshu.diandian.get` |
| 点点 AI 回答（App） | [小红书点点 App 回答](https://dataxapi.com/zh/apis/xiaohongshu/app/diandian/get/?ref=gh-xiaohongshu-api) | 把问题发给小红书点点的手机 App 端，取回回答全文和它引用的小红书笔记。可选整屏截图或仅提到品牌时截图。用登录账号采集，回答可能受账号习惯影响。 | $0.25356 起，选项全开一次最多 $0.27648 | `xiaohongshu.app.diandian.get` |
| 点点 AI 回答（网页） | [小红书点点网页版回答与截图](https://dataxapi.com/zh/apis/xiaohongshu/web/diandian/get/?ref=gh-xiaohongshu-api) | 取网页版小红书点点的回答和来源，查看引用笔记的标题和摘要。可选整屏截图或仅提到品牌时截图。 | $0.25356 起，选项全开一次最多 $0.27648 | `xiaohongshu.web.diandian.get` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：搜小红书上最近关于露营装备的笔记，按点赞列出前 10 篇，再读第一篇的评论，总结大家在问什么。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 小红书数据怎么采集？官方后台、插件、爬虫、数据接口怎么选

5 种办法，看你要谁的数据、要多少：自己账号的数据在小红书创作服务平台看，投放的合作笔记在蒲公英看；别人的公开笔记、评论和博主，几十条以内手动或用插件，量大、要定期取，就自己写爬虫或用数据接口。用 DataXAPI，搜一次笔记 $0.02（一页约 20 篇），不用你的小红书账号。DataXAPI 有多个小红书接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/how-to-collect-xiaohongshu-data/?ref=gh-xiaohongshu-api

### 小红书数据接口哪个好？官方开放平台、第三方接口、自己爬怎么选

小红书开放平台目前只开放用户基本信息，读笔记的权限还写着规划中。所以要公开笔记和评论只有两条路：自己爬，或者用第三方接口。DataXAPI 有小红书接口，一把 Key 就能调，不用你的账号和 Cookie。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/best-xiaohongshu-data-api/?ref=gh-xiaohongshu-api

### 小红书开放平台能拿到笔记和评论吗

目前拿不到。它的文档只开放了一个权限 basic_info（授权用户的昵称、头像、性别、地区），读笔记写的是规划中，API 参考里也只有授权和基本信息相关的接口。DataXAPI 有多个小红书接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/xiaohongshu-open-platform-api/?ref=gh-xiaohongshu-api

### 小红书爬虫总被封，自己维护和按次调用各要花多少

30 个词每天各搜一页，一个月 $18：搜索一页 $0.02，不用你的账号、Cookie 和代理。自己维护的爬虫没有按次费，花的是账号、代理、服务器和每次被封后修它的工时。把这些一个月的钱加起来，除以单价，就是两边打平的调用次数。DataXAPI 有多个小红书接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/xiaohongshu-scraper-blocked-cost/?ref=gh-xiaohongshu-api

### xiaohongshu-mcp 登录老失效，有不用登录的小红书 MCP 吗

只读数据的话有。xiaohongshu-mcp 走的是你自己的账号，Cookie 过期、同一账号在别的网页端登录，都会掉线。DataXAPI 的 MCP 用一把 Key 读公开的笔记和评论，不用你的账号和 Cookie，一次 $0.02 起。它不能发笔记、点赞、评论。DataXAPI 有多个小红书接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/xiaohongshu-mcp-without-login/?ref=gh-xiaohongshu-api

### 蒲公英博主怎么批量导出

搜 5 页约 100 位博主，$0.2：调 xiaohongshu.pgy.creators.search 加 view=full，每页 $0.04，带报价和阅读、互动中位数。入围的再用 xiaohongshu.pgy.creators.metrics 和 xiaohongshu.pgy.creators.audience.get 取数据表现和粉丝画像，各 $0.04。一把 Key，不用登录你的蒲公英。DataXAPI 有多个小红书接口，一次 $0.015 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/export-xiaohongshu-pgy-creators/?ref=gh-xiaohongshu-api

### 小红书低粉爆文怎么找：筛选条件、真实结果和手工找法

低粉爆文就是账号没多少粉丝、单篇却跑出来的笔记。用 DataXAPI 的小红书热门笔记榜，输入你的赛道词，每页 $0.04，这次每个词首屏 34 条，都带粉丝数、阅读、点赞和收藏，按“粉丝不超过 5,000、点赞不低于 1,000、收藏不低于点赞的三成”筛一遍就有名单；不花钱也能在 App 里手工找，慢一些。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/xiaohongshu-low-fan-viral-notes/?ref=gh-xiaohongshu-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯小红书博主、关键词和笔记，有新的推到飞书、企业微信、钉钉、Slack、Discord
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把小红书视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive)：微博热搜历史，连同抖音、知乎、B 站、快手的热榜：每天存档，可以直接下载
- [xiaohongshu-mcp-no-login](https://github.com/data-x-api/xiaohongshu-mcp-no-login)：不用登录的小红书 MCP
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login)：不用扫码的公众号 MCP
- [xiaohongshu-douyin-influencer-rates](https://github.com/data-x-api/xiaohongshu-douyin-influencer-rates)：小红书、抖音达人报价批量查：按类目、粉丝数、报价找，存成 CSV
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder)：给一个关键词找低粉爆款：粉丝不多却火了的内容，按赞是粉丝的几倍排
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 d47997e3f68b38b0、价格版本 197；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-xiaohongshu-api) 为准。</sub>
