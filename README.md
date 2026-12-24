# 小红书数据接口（Xiaohongshu / RedNote API）：笔记、评论、博主、热点、蒲公英达人和关键词指数

**小红书数据 API · 小红书笔记搜索 · 小红书评论采集 · 博主主页和笔记 · 蒲公英达人报价 · 小红书关键词指数**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-xiaohongshu-api) 的小红书接口说明和能直接跑的脚本：37 个接口，一把 Key，按次付费，$0.02 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-xiaohongshu-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-xiaohongshu-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 最常用的接口

DataXAPI 的客户近 30 天里调用最多的几个，从多到少：

| 接口 | 拿到什么 | 价格 |
|---|---|---|
| [小红书笔记搜索](https://dataxapi.com/zh/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书笔记：标题、正文、作者、互动数、图片，链接带访问令牌可直接打开；标明哪条是报备过的品牌合作笔记。可按综合、最新、最多点赞、最多评论、最多收藏排，可只要视频或图文笔记、只要一天、一周或半年内发布的。 | $0.02 一次 |
| [小红书笔记详情](https://dataxapi.com/zh/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一篇小红书笔记：标题、正文、作者、互动数、图片，以及是不是报备过的品牌合作笔记。 | $0.02 一次 |
| [小红书笔记评论](https://dataxapi.com/zh/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一页小红书一级评论，按时间从新到旧，也可按最热：正文、评论者、点赞数、回复数、发布时间。 | $0.02 一次 |
| [小红书用户笔记](https://dataxapi.com/zh/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取一页该账号发布的小红书笔记：标题、正文、互动数、图片、是否置顶。 | $0.02 一次 |
| [小红书用户资料](https://dataxapi.com/zh/apis/xiaohongshu/users/get/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取小红书账号资料：昵称、小红书号、简介、粉丝数、关注数、笔记数、是否认证，以及主页显示的性别和自填地区。 | $0.02 一次 |
| [小红书蒲公英关键词逐日搜索指数](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | 按一个关键词取它在小红书上最近约三个月逐日的搜索指数（蒲公英），并带每天和这个词有关的笔记数、曝光数、阅读数和互动数。时间范围由平台定，不能选；搜索指数是平台算出的指数，不是搜索次数；日期是中国时间（UTC+8）的自然日。 | $0.04 一次 |
| [小红书用户搜索](https://dataxapi.com/zh/apis/xiaohongshu/users/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书账号：用户编号、小红书号、昵称、头像、是否认证。 | $0.02 一次 |
| [小红书热点](https://dataxapi.com/zh/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | 取小红书创作灵感里的热点话题：名称和平台给的热度值。 | $0.02 一次 |

## 全部 37 个接口

### 笔记

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书笔记搜索](https://dataxapi.com/zh/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书笔记：标题、正文、作者、互动数、图片，链接带访问令牌可直接打开；标明哪条是报备过的品牌合作笔记。可按综合、最新、最多点赞、最多评论、最多收藏排，可只要视频或图文笔记、只要一天、一周或半年内发布的。 | $0.02 一次 | `xiaohongshu.notes.search` |
| [小红书笔记详情](https://dataxapi.com/zh/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一篇小红书笔记：标题、正文、作者、互动数、图片，以及是不是报备过的品牌合作笔记。 | $0.02 一次 | `xiaohongshu.notes.get` |
| [小红书笔记评论](https://dataxapi.com/zh/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一页小红书一级评论，按时间从新到旧，也可按最热：正文、评论者、点赞数、回复数、发布时间。 | $0.02 一次 | `xiaohongshu.notes.comments.list` |
| [小红书无水印原图和实况图下载地址](https://dataxapi.com/zh/apis/xiaohongshu/notes/media/get/?ref=gh-xiaohongshu-api) | 给一篇小红书图文笔记的编号、链接或分享文字，返回每张图片的无水印原图地址（平台保存的最大尺寸，带宽高和格式），实况图另给那段视频的地址；地址不用带请求头，过期了再调一次即可。只用于图文笔记，视频笔记用 xiaohongshu.videos.media.get。 | $0.02 一次 | `xiaohongshu.notes.media.get` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书用户笔记](https://dataxapi.com/zh/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取一页该账号发布的小红书笔记：标题、正文、互动数、图片、是否置顶。 | $0.02 一次 | `xiaohongshu.users.notes.list` |
| [小红书用户资料](https://dataxapi.com/zh/apis/xiaohongshu/users/get/?ref=gh-xiaohongshu-api) | 按用户编号或主页链接取小红书账号资料：昵称、小红书号、简介、粉丝数、关注数、笔记数、是否认证，以及主页显示的性别和自填地区。 | $0.02 一次 | `xiaohongshu.users.get` |
| [小红书用户搜索](https://dataxapi.com/zh/apis/xiaohongshu/users/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书账号：用户编号、小红书号、昵称、头像、是否认证。 | $0.02 一次 | `xiaohongshu.users.search` |

### 蒲公英（达人和关键词指数）

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书蒲公英关键词逐日搜索指数](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | 按一个关键词取它在小红书上最近约三个月逐日的搜索指数（蒲公英），并带每天和这个词有关的笔记数、曝光数、阅读数和互动数。时间范围由平台定，不能选；搜索指数是平台算出的指数，不是搜索次数；日期是中国时间（UTC+8）的自然日。 | $0.04 一次 | `xiaohongshu.pgy.keywords.history` |
| [小红书蒲公英关联词](https://dataxapi.com/zh/apis/xiaohongshu/pgy/keywords/related/?ref=gh-xiaohongshu-api) | 按一个关键词取小红书用户搜它之前和之后还会搜的词（蒲公英），各带相关度名次、搜索指数、相关笔记数和阅读数，用来拓词选题。搜索指数是平台算出的指数，不是搜索次数；平台不给数的词，这几项为 null。 | $0.04 一次 | `xiaohongshu.pgy.keywords.related` |
| [小红书蒲公英博主搜索](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/search/?ref=gh-xiaohongshu-api) | 按搜索词找蒲公英上的小红书博主（按博主写的内容匹配）：博主编号、昵称、小红书号、所在地、内容类目、粉丝数，完整档另有图文和视频报价、阅读和互动中位数。也可以按蒲公英找博主的筛选条件找，或和搜索词一起用：粉丝数、报价、预估 CPM、日常和合作笔记的阅读与互动中位数、主做图文或视频、博主类目、擅长内容、人设、所在地、性别、粉丝性别和年龄、近期合作行业，可剔除低活跃和掉粉的；按粉丝数、报价、阅读、互动、外溢进店、阅读单价、回复率、涨粉、完播率等排序。一次搜索最多翻到前 5000 位。其他蒲公英接口要的博主编号从这里取。 | $0.04 一次 | `xiaohongshu.pgy.creators.search` |
| [小红书蒲公英博主详情](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主在蒲公英上的资料：昵称、小红书号、所在地、内容类目、粉丝数，完整档另有图文和视频报价、最低报价、接不接图文和视频合作、商业笔记数和近 30 天合作笔记数、阅读和互动中位数、性别、内容特征和人设标签、合作过的行业、签约机构（MCN）、获赞与收藏。 | $0.04 一次 | `xiaohongshu.pgy.creators.get` |
| [小红书蒲公英博主粉丝画像](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/audience/get/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主的粉丝画像：性别、年龄、省份、城市、兴趣、设备各段的占比，和数据是哪一天的。 | $0.04 一次 | `xiaohongshu.pgy.creators.audience.get` |
| [小红书蒲公英博主数据表现](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主近 30 天或 90 天日常笔记或合作笔记的数据表现：笔记数和视频笔记数，曝光、阅读、互动、涨粉的中位数，互动率，完播率，点赞过百和过千的笔记占比，和超过了多少同类博主；曝光和阅读来自发现页、搜索、关注页等入口的占比。完整档另有逐篇笔记的曝光、阅读、互动和比中位数高出多少，以及长效笔记（约半年前发布的笔记）近期和长效阅读的数和来源。 | $0.04 一次 | `xiaohongshu.pgy.creators.metrics` |
| [小红书蒲公英博主笔记](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/notes/list/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取一页这位小红书博主的笔记（蒲公英的“笔记案例”），带蒲公英给的数据：阅读数、点赞数、收藏数、外溢进店人数、是否商业合作和合作品牌、是否带过付费推广流量。可只看合作笔记、跨域合作笔记、图文或视频，按最新、阅读最多或互动最多排，按内容特征或类目筛，阅读数可只算自然流量。 | $0.04 一次 | `xiaohongshu.pgy.creators.notes.list` |
| [小红书蒲公英博主粉丝趋势](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/followers/history/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主最近 30 天或 60 天每天的粉丝数，以及这段时间净增多少、涨了百分之几。看博主有没有在涨粉、有没有突然掉粉或刷粉。 | $0.04 一次 | `xiaohongshu.pgy.creators.followers.history` |
| [小红书蒲公英相似博主](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/related/?ref=gh-xiaohongshu-api) | 给一个蒲公英博主编号，取蒲公英推荐的和他相似的小红书博主：博主编号、昵称、小红书号、所在地、内容类目、粉丝数，完整档另有报价和阅读、互动中位数。一次 4 位（蒲公英一页就 4 位），通常共几位到几十位，可以翻页。 | $0.04 一次 | `xiaohongshu.pgy.creators.related` |
| [小红书蒲公英内容广场热门笔记](https://dataxapi.com/zh/apis/xiaohongshu/pgy/notes/trending/?ref=gh-xiaohongshu-api) | 取蒲公英内容广场的热门笔记榜：小红书热门、产品种草、电商推广、蒲公英合作等 8 个榜，看整榜或只看和某个词有关的，近 3、7、14、30 天，可只要图文或视频。每条有标题、发布时间、阅读、点赞、收藏、评论、图片，和博主的编号、昵称、粉丝数。不用给编号，适合找爆款和选题。 | $0.04 一次 | `xiaohongshu.pgy.notes.trending` |
| [小红书蒲公英博主合作成本和数据概览](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/costs/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主的合作成本：图文和视频的预估 CPM、预估互动单价、预估阅读单价、预估外溢进店单价，每项都带优于多少同行；还有单篇笔记曝光、阅读、互动、外溢进店的中位数，近 30 天粉丝增长率和发布笔记数，邀约 48 小时回复率和“好联系”标记，近 7 天活跃天数和“活跃”标记，蒲公英标的优势，内容类型占比和合作过的行业。可看日常笔记或合作笔记两种口径。 | $0.04 一次 | `xiaohongshu.pgy.creators.costs.metrics` |
| [小红书蒲公英博主粉丝概览](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/followers/metrics/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主粉丝的质量：粉丝数和近 30 天净增，活跃粉丝、互动粉丝、阅读粉丝、购买粉丝各有多少、占全部粉丝的比例，和超过了多少同类博主。看粉丝是不是真的在看、在买。 | $0.04 一次 | `xiaohongshu.pgy.creators.followers.metrics` |
| [小红书蒲公英博主核心数据趋势](https://dataxapi.com/zh/apis/xiaohongshu/pgy/creators/costs/history/?ref=gh-xiaohongshu-api) | 按蒲公英博主编号取这位小红书博主最近 30 天或 90 天每天的核心数据：CPM、CPE（互动单价）、CPV（阅读单价）、外溢进店单价，和单篇笔记曝光、阅读、互动、外溢进店人数的中位数，以及整段的汇总。可看日常笔记或合作笔记两种口径，看博主的投放性价比是在变好还是变差。 | $0.04 一次 | `xiaohongshu.pgy.creators.costs.history` |
| [小红书蒲公英笔记数据](https://dataxapi.com/zh/apis/xiaohongshu/pgy/notes/get/?ref=gh-xiaohongshu-api) | 按笔记编号取蒲公英给品牌看的这篇小红书笔记的数据：曝光、阅读、点赞、收藏、评论、分享、带来的涨粉，报备的合作品牌，品牌组件（评论区、正文、底部）的点击率档位，以及标题、正文、图片、发布时间和博主编号。合作笔记结案、核对博主交付用。蒲公英只给自己博主的笔记数据，取不到数据的笔记（如品牌自己发的）返回 404。 | $0.04 一次 | `xiaohongshu.pgy.notes.get` |
| [小红书蒲公英内容广场搜索](https://dataxapi.com/zh/apis/xiaohongshu/pgy/posts/search/?ref=gh-xiaohongshu-api) | 按关键词搜蒲公英内容广场的笔记：标题、类型、发布日期、阅读量和收藏量，看什么内容正在跑量。 | $0.035 一次 | `xiaohongshu.pgy.posts.search` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书热点](https://dataxapi.com/zh/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | 取小红书创作灵感里的热点话题：名称和平台给的热度值。 | $0.02 一次 | `xiaohongshu.trends.list` |

### 商城商品

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书商品搜索](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书商城的商品：标题、现价和原价（人民币）、已售件数、图片、店铺。看到的是 App 海外地区版本的商城（地区每次可能不同），促销和能不能买可能和国内用户看到的不一样。 | $0.02 一次 | `xiaohongshu.shop.products.search` |
| [小红书商品详情](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/get/?ref=gh-xiaohongshu-api) | 按商品编号取小红书商城的一件商品：标题、现价和原价（人民币）、图片、评分、评价数、店铺。看到的是 App 海外地区版本的商品页（地区每次可能不同），促销和能不能买可能和国内用户看到的不一样。 | $0.02 一次 | `xiaohongshu.shop.products.get` |
| [小红书商品评价](https://dataxapi.com/zh/apis/xiaohongshu/shop/products/reviews/list/?ref=gh-xiaohongshu-api) | 按商品编号取小红书商城这件商品排在最前的一页买家评价：正文、评分、买的规格、晒图、点赞数。 | $0.02 一次 | `xiaohongshu.shop.products.reviews.list` |

### 视频

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书视频笔记详情（视频地址和字幕）](https://dataxapi.com/zh/apis/xiaohongshu/videos/get/?ref=gh-xiaohongshu-api) | 按笔记编号或链接取一篇小红书视频笔记：标题、正文、作者、互动数，加上视频文件地址、时长、封面、平台生成的中文字幕（SRT，可当文字稿），以及是不是报备过的品牌合作笔记。只用于视频笔记；图文笔记用笔记详情。 | $0.02 一次 | `xiaohongshu.videos.get` |
| [小红书视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | 给一篇小红书视频笔记的链接、分享文案或编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同标题、作者和时长；平台给视频生成了字幕的直接用字幕，没有的识别语音，可以区分说话人。每次收费，识别语音的另按视频分钟数收，用平台字幕的不另收，没人说话不收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.02 一次，另按视频每分钟 $0.0038 | `xiaohongshu.videos.transcript.get` |
| [小红书无水印视频下载地址（各档清晰度和字幕）](https://dataxapi.com/zh/apis/xiaohongshu/videos/media/get/?ref=gh-xiaohongshu-api) | 给一篇小红书视频笔记的编号、链接或分享文字，返回无水印视频的全部文件地址：每种编码（H.264、H.265 等）的每档清晰度，带宽高、码率和大小，另有备用地址，以及封面和平台生成的字幕文件（SRT，按语言给）；地址不用带请求头，取不到了再调一次即可。只用于视频笔记，图文笔记用 xiaohongshu.notes.media.get。 | $0.02 一次 | `xiaohongshu.videos.media.get` |

### 图片

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书图片搜索](https://dataxapi.com/zh/apis/xiaohongshu/images/search/?ref=gh-xiaohongshu-api) | 按搜索词取一页小红书图片，每条是一张图片和它所在的笔记：图片地址、笔记的标题、正文、作者、点赞、评论、收藏、分享数。分享数在这里给不了（总是 0，不交付），要看分享数请用笔记详情 xiaohongshu.notes.get。 | $0.02 一次 | `xiaohongshu.images.search` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书评论回复](https://dataxapi.com/zh/apis/xiaohongshu/comments/replies/list/?ref=gh-xiaohongshu-api) | 按评论编号和它所在的笔记编号取一页回复：正文、回复者、点赞数、发布时间、回复的是哪一条。 | $0.02 一次 | `xiaohongshu.comments.replies.list` |

### 话题

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书话题笔记](https://dataxapi.com/zh/apis/xiaohongshu/topics/notes/list/?ref=gh-xiaohongshu-api) | 按话题页编号取该话题下的热门笔记：标题、正文、作者、互动数、图片、话题标签。 | $0.02 一次 | `xiaohongshu.topics.notes.list` |
| [小红书话题详情](https://dataxapi.com/zh/apis/xiaohongshu/topics/get/?ref=gh-xiaohongshu-api) | 按话题页编号取一个小红书话题：名称、简介、浏览数、讨论数、分享链接。 | $0.02 一次 | `xiaohongshu.topics.get` |

### 关键词

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书搜索框联想词](https://dataxapi.com/zh/apis/xiaohongshu/keywords/related/?ref=gh-xiaohongshu-api) | 按关键词取小红书搜索框里输入这个词时给的联想词（下拉补全），按小红书列出的顺序排，一次约 10 个。只有词和名次，没有指数。 | $0.02 一次 | `xiaohongshu.keywords.related` |

### diandian

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书点点网页版回答](https://dataxapi.com/zh/apis/xiaohongshu/diandian/get/?ref=gh-xiaohongshu-api) | 把问题发给网页版小红书点点，取回回答全文和它引用的小红书笔记。官方分享链接拿到才给。 | $0.12684 一次 | `xiaohongshu.diandian.get` |

### app

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书点点 App 回答](https://dataxapi.com/zh/apis/xiaohongshu/app/diandian/get/?ref=gh-xiaohongshu-api) | 把问题发给小红书点点的手机 App 端，取回回答全文和它引用的小红书笔记。可选整屏截图或仅提到品牌时截图。用登录账号采集，回答可能受账号习惯影响。 | $0.25356 起，选项全开一次最多 $0.27648 | `xiaohongshu.app.diandian.get` |

### web

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [小红书点点网页版回答与截图](https://dataxapi.com/zh/apis/xiaohongshu/web/diandian/get/?ref=gh-xiaohongshu-api) | 取网页版小红书点点的回答和来源，查看引用笔记的标题和摘要。可选整屏截图或仅提到品牌时截图。 | $0.25356 起，选项全开一次最多 $0.27648 | `xiaohongshu.web.diandian.get` |

## 真实返回长什么样

**小红书笔记搜索**（`xiaohongshu.notes.search`，参数 `{"query":"咖啡"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "image",
        "title": "…",
        "text": "…",
        "published_at": "2026-05-17T05:25:25.000Z",
        "author": {
          "id": "…",
          "username": "…",
          "name": "…",
          "avatar_url": "https://example.com/…"
        },
        "metrics": {
          "likes": 48,
          "comments": 21,
          "shares": 5,
          "favorites": 10
        },
        "images": [
          "https://example.com/…"
        ]
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T19:43:26.000Z",
    "has_more": true,
    "returned": 15
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-xiaohongshu-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/xiaohongshu/notes/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 咖啡` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯小红书博主、关键词和笔记，有新的推到飞书、企业微信、钉钉、Slack、Discord
- [data-x-api/bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把小红书视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Xiaohongshu (RedNote) API from DataXAPI searches notes by keyword and reads notes, comments, accounts, topics and trends as JSON. It also covers shop products and PGY (蒲公英) creator rates, audiences and keyword index. There are 37 endpoints from $0.02 a call, and you need no RedNote account, Chinese phone number or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-xiaohongshu-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-xiaohongshu-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-xiaohongshu-api)

### All 37 endpoints

#### Notes

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu note search](https://dataxapi.com/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu notes by terms: title, text, author, engagement counts, images, and a link that opens. Each says whether it is a brand partnership note on record. By relevance, newest, most liked, most commented or most saved; video or image notes only; published in the last day, week or half year. | $0.02 a call | `xiaohongshu.notes.search` |
| [Xiaohongshu note detail](https://dataxapi.com/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu note by ID or link: title, text, author, engagement counts, images. It also says whether it is a brand partnership note on record. | $0.02 a call | `xiaohongshu.notes.get` |
| [Xiaohongshu note comments](https://dataxapi.com/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | Get a page of top-level comments on a Xiaohongshu note by ID or link, newest first or hottest first: text, commenter, likes, reply count, time posted. | $0.02 a call | `xiaohongshu.notes.comments.list` |
| [RedNote (Xiaohongshu) image downloader, originals and live photos](https://dataxapi.com/apis/xiaohongshu/notes/media/get/?ref=gh-xiaohongshu-api) | Give a RedNote (Xiaohongshu) image note by ID, link or share text and get each picture's address without watermark, at the largest size the platform keeps, with its width, height and format, and for a live photo the address of its video. The addresses need no headers; once they expire, another call gives new ones. Image notes only; a video note's files are xiaohongshu.videos.media.get's. | $0.02 a call | `xiaohongshu.notes.media.get` |

#### Videos

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu video note with its video and subtitles](https://dataxapi.com/apis/xiaohongshu/videos/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu video note by ID or link: title, text, author, engagement counts, plus the video file's address, its length, its cover, the Chinese subtitles the platform made (SRT, usable as a transcript) and whether it is a brand partnership note on record. Video notes only; an image note is the note detail's. | $0.02 a call | `xiaohongshu.videos.get` |
| [Xiaohongshu video transcript (video to text)](https://dataxapi.com/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | Give a Xiaohongshu video note's link, share text or ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the title, author and length; the platform's own subtitles where it made them, the speech recognised where it did not, and speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised (not when the platform's subtitles are used). A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.02 a call, plus $0.0038 a minute of video | `xiaohongshu.videos.transcript.get` |
| [RedNote (Xiaohongshu) video downloader](https://dataxapi.com/apis/xiaohongshu/videos/media/get/?ref=gh-xiaohongshu-api) | Give a RedNote (Xiaohongshu) video note by ID, link or share text and get the address of every file of its video, without watermark: each quality in each codec (H.264, H.265 and the like) with its width, height, bit rate and size and backup addresses, the cover, and the subtitle files the platform made (SRT, by language). The addresses need no headers; once one stops working, another call gives new ones. Video notes only; an image note's pictures are xiaohongshu.notes.media.get's. | $0.02 a call | `xiaohongshu.videos.media.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu user notes](https://dataxapi.com/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | Get a page of the notes a Xiaohongshu account posted, by user ID or profile link: title, text, engagement counts, images, whether pinned. | $0.02 a call | `xiaohongshu.users.notes.list` |
| [Xiaohongshu user profile](https://dataxapi.com/apis/xiaohongshu/users/get/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu account by user ID or profile link: name, handle, bio, follower, following and note counts, verification, and the gender and region its profile shows. | $0.02 a call | `xiaohongshu.users.get` |
| [Xiaohongshu user search](https://dataxapi.com/apis/xiaohongshu/users/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu accounts by terms: user ID, handle, name, avatar, verification. | $0.02 a call | `xiaohongshu.users.search` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu comment replies](https://dataxapi.com/apis/xiaohongshu/comments/replies/list/?ref=gh-xiaohongshu-api) | Get a page of replies to a Xiaohongshu comment, by the comment's ID and its note's ID: text, replier, likes, time posted, which comment it answers. | $0.02 a call | `xiaohongshu.comments.replies.list` |

#### PGY creator marketplace and keyword index

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu PGY keyword search index](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | Get a keyword's day-by-day search index on Xiaohongshu over about the last three months, from the platform's creator marketplace, with each day's notes about the keyword and how often they were shown, read and engaged with. The platform sets the period; it cannot be chosen. The search index is the platform's index, not a count of searches; days are calendar days in China time (UTC+8). | $0.04 a call | `xiaohongshu.pgy.keywords.history` |
| [Xiaohongshu PGY related keywords](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/related/?ref=gh-xiaohongshu-api) | Get what people search on Xiaohongshu before and after a keyword, from the platform's creator marketplace, each with its place by relevance, its search index, the notes about it and their reads: for expanding a seed keyword. The search index is the platform's index, not a count of searches; for a word the platform gives no figures for, these are null. | $0.04 a call | `xiaohongshu.pgy.keywords.related` |
| [Xiaohongshu PGY creator search](https://dataxapi.com/apis/xiaohongshu/pgy/creators/search/?ref=gh-xiaohongshu-api) | Find Xiaohongshu creators on PGY by search terms, by the filters of PGY's creator square, or both: followers, the price of a sponsored note, estimated CPM, median reads and interactions of everyday and sponsored notes, image or video creators, content category, content feature, persona, where they are, gender, followers' gender and age, industry worked with lately; leaving out the inactive and those losing followers; ordered by followers, price, reads, interactions, shop visits, cost per read, invitations answered, growth, completion and more. Each with creator ID, name, handle, location, content categories and followers, and in the full view prices and medians. A search goes as far as its first 5,000 creators. The creator ID the other PGY endpoints take comes from here. | $0.04 a call | `xiaohongshu.pgy.creators.search` |
| [Xiaohongshu PGY creator detail](https://dataxapi.com/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's profile on PGY by creator ID: name, handle, location, content categories, followers, and in the full view what an image note and a video note cost, the least a note costs and whether each is open, sponsored notes in all and in the last 30 days, median reads and interactions, gender, content and persona tags, industries worked with, the agency (MCN) and likes and saves in all. | $0.04 a call | `xiaohongshu.pgy.creators.get` |
| [Xiaohongshu PGY creator audience profile](https://dataxapi.com/apis/xiaohongshu/pgy/creators/audience/get/?ref=gh-xiaohongshu-api) | Get who follows a Xiaohongshu creator, by PGY creator ID: the share of each segment by gender, age, province, city, interest and device, and the day the figures are of. | $0.04 a call | `xiaohongshu.pgy.creators.audience.get` |
| [Xiaohongshu PGY creator metrics](https://dataxapi.com/apis/xiaohongshu/pgy/creators/metrics/?ref=gh-xiaohongshu-api) | Get how a Xiaohongshu creator's everyday or sponsored notes did over the last 30 or 90 days, by PGY creator ID: notes and video notes, median impressions, reads, interactions and follows, engagement and completion ratios, the share of notes past 100 and 1,000 likes, the standing among comparable creators, and the share of impressions and reads from the explore feed, search, the following feed and other entry points. The full view adds each note's impressions, reads and interactions and how far each is above the median, and long-term notes (published about half a year back): their recent and long-term reads and where those came from. | $0.04 a call | `xiaohongshu.pgy.creators.metrics` |
| [Xiaohongshu PGY creator notes](https://dataxapi.com/apis/xiaohongshu/pgy/creators/notes/list/?ref=gh-xiaohongshu-api) | Get a page of a Xiaohongshu creator's notes by PGY creator ID (PGY's note cases), with the figures PGY gives for each: reads, likes, saves, shop visitors, whether it was sponsored and for which brand, and whether paid promotion sent it traffic. Sponsored, cross-domain sponsored, image or video notes alone; newest, most read or most engaged first; by content feature or category; reads of organic traffic alone. | $0.04 a call | `xiaohongshu.pgy.creators.notes.list` |
| [Xiaohongshu PGY creator follower history](https://dataxapi.com/apis/xiaohongshu/pgy/creators/followers/history/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's follower count for each of the last 30 or 60 days, by PGY creator ID, with the net gain over the period and that gain as a share. Shows whether a creator is growing, or lost or bought followers all at once. | $0.04 a call | `xiaohongshu.pgy.creators.followers.history` |
| [Xiaohongshu PGY similar creators](https://dataxapi.com/apis/xiaohongshu/pgy/creators/related/?ref=gh-xiaohongshu-api) | Give a PGY creator ID and get the Xiaohongshu creators PGY recommends as similar: creator ID, name, handle, location, content categories, followers, and in the full view what a note with them costs and median reads and interactions. Four a call (PGY shows four a page), usually a handful to a few dozen in all, page by page. | $0.04 a call | `xiaohongshu.pgy.creators.related` |
| [Xiaohongshu PGY trending notes](https://dataxapi.com/apis/xiaohongshu/pgy/notes/trending/?ref=gh-xiaohongshu-api) | Get the trending notes of PGY's content square: eight boards such as Xiaohongshu hot, product seeding, e-commerce promotion and PGY sponsored, the whole board or the notes about some words, over the last 3, 7, 14 or 30 days, image or video notes only if wanted. Each note with its title, time published, reads, likes, saves, comments and pictures, and the creator's ID, name and followers. No ID needed: a way to find what is working and what to post about. | $0.04 a call | `xiaohongshu.pgy.notes.trending` |
| [Xiaohongshu PGY creator costs and data summary](https://dataxapi.com/apis/xiaohongshu/pgy/creators/costs/metrics/?ref=gh-xiaohongshu-api) | Get what a Xiaohongshu creator is expected to cost, by PGY creator ID: the estimated CPM, cost per interaction, cost per read and cost per shop visitor of an image note and of a video note, each with the share of comparable creators it beats; the median impressions, reads, interactions and shop visitors of a note, follower growth and notes published over 30 days, the share of invitations answered within 48 hours and the "easy to reach" mark, active days of the last 7 and the "active" mark, the strength PGY marks, the content mix and the industries worked with. Of everyday or of sponsored notes. | $0.04 a call | `xiaohongshu.pgy.creators.costs.metrics` |
| [Xiaohongshu PGY creator follower summary](https://dataxapi.com/apis/xiaohongshu/pgy/creators/followers/metrics/?ref=gh-xiaohongshu-api) | Get how much a Xiaohongshu creator's followers are worth, by PGY creator ID: followers and the net gain over 30 days, how many are active, engaged, reading and buying, each as a share of all followers and against comparable creators. Shows whether the followers really read and buy. | $0.04 a call | `xiaohongshu.pgy.creators.followers.metrics` |
| [Xiaohongshu PGY creator core figures history](https://dataxapi.com/apis/xiaohongshu/pgy/creators/costs/history/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's core figures for each of the last 30 or 90 days, by PGY creator ID: CPM, CPE (cost per interaction), CPV (cost per read), cost per shop visitor, and the median impressions, reads, interactions and shop visitors of a note, with the same figures for the whole period. Of everyday or of sponsored notes: shows whether a creator is getting better or worse value. | $0.04 a call | `xiaohongshu.pgy.creators.costs.history` |
| [Xiaohongshu PGY note metrics](https://dataxapi.com/apis/xiaohongshu/pgy/notes/get/?ref=gh-xiaohongshu-api) | Get the figures PGY shows a brand for one Xiaohongshu note, by note ID: impressions, reads, likes, saves, comments, shares and the follows it brought, the brand it was reported for, the click-through band of the brand's components (comment area, text, bottom), and its title, text, pictures, time published and creator ID. For closing a sponsored note's campaign and checking what a creator delivered. PGY keeps figures for its creators' notes only; a note it has none for (such as a brand's own) is a 404. | $0.04 a call | `xiaohongshu.pgy.notes.get` |
| [Xiaohongshu PGY content search](https://dataxapi.com/apis/xiaohongshu/pgy/posts/search/?ref=gh-xiaohongshu-api) | Search the notes in Xiaohongshu's PGY (蒲公英) content square: title, type, date, reads and saves. | $0.035 a call | `xiaohongshu.pgy.posts.search` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu trends](https://dataxapi.com/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | Get the hot topics Xiaohongshu suggests to creators: name and the platform's heat score. | $0.02 a call | `xiaohongshu.trends.list` |

#### Shop products

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu product search](https://dataxapi.com/apis/xiaohongshu/shop/products/search/?ref=gh-xiaohongshu-api) | Search the products of Xiaohongshu's shop by terms: title, current and original price in yuan, units sold, picture, shop. What is seen is the shop of the app's version for a region abroad (the region may differ from one call to the next): promotions and whether an item can be bought may not be what a user in China sees. | $0.02 a call | `xiaohongshu.shop.products.search` |
| [Xiaohongshu product detail](https://dataxapi.com/apis/xiaohongshu/shop/products/get/?ref=gh-xiaohongshu-api) | Get a product of Xiaohongshu's shop by its ID: title, current and original price in yuan, pictures, rating, reviews, shop. What is seen is the product's page in the app's version for a region abroad (the region may differ from one call to the next): promotions and whether it can be bought may not be what a user in China sees. | $0.02 a call | `xiaohongshu.shop.products.get` |
| [Xiaohongshu product reviews](https://dataxapi.com/apis/xiaohongshu/shop/products/reviews/list/?ref=gh-xiaohongshu-api) | Get the first page of buyers' reviews of a product of Xiaohongshu's shop by the product's ID: text, rating, variant bought, pictures, likes. | $0.02 a call | `xiaohongshu.shop.products.reviews.list` |

#### Images

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu image search](https://dataxapi.com/apis/xiaohongshu/images/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu pictures by terms, a page at a time; each result is one picture with the note it belongs to: the picture's address, the note's title, text, author, likes, comments, saves and shares. Shares are not given here (they always read 0, so they are left out); xiaohongshu.notes.get gives a note's shares. | $0.02 a call | `xiaohongshu.images.search` |

#### Topics

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu topic notes](https://dataxapi.com/apis/xiaohongshu/topics/notes/list/?ref=gh-xiaohongshu-api) | Get the trending notes under a Xiaohongshu topic by its page ID: title, text, author, engagement counts, images, hashtags. | $0.02 a call | `xiaohongshu.topics.notes.list` |
| [Xiaohongshu topic detail](https://dataxapi.com/apis/xiaohongshu/topics/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu topic by its page ID: name, description, views, the discussion count the page shows, share link. | $0.02 a call | `xiaohongshu.topics.get` |

#### Search keywords

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu search suggestions](https://dataxapi.com/apis/xiaohongshu/keywords/related/?ref=gh-xiaohongshu-api) | Get the suggestions Xiaohongshu's search box lists as a keyword is typed into it (autocomplete), in the order it lists them, about 10 at a time. The words and their places only, with no index. | $0.02 a call | `xiaohongshu.keywords.related` |

#### Diandian answers (API)

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu Diandian answers](https://dataxapi.com/apis/xiaohongshu/diandian/get/?ref=gh-xiaohongshu-api) | Send a question to Diandian, Xiaohongshu's AI assistant, on the web and get the answer and the notes it cites. Official share links are included when available. | $0.12684 a call | `xiaohongshu.diandian.get` |

#### Diandian answers (app)

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu Diandian app answers](https://dataxapi.com/apis/xiaohongshu/app/diandian/get/?ref=gh-xiaohongshu-api) | Send a question to Diandian, Xiaohongshu's AI assistant, in its app and get the answer and the notes it cites. Options include full or mention-only screenshots. Collected while signed in. Account history may affect the answer. | From $0.25356, at most $0.27648 with every option | `xiaohongshu.app.diandian.get` |

#### Diandian answers (web)

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Xiaohongshu Diandian web answers with screenshots](https://dataxapi.com/apis/xiaohongshu/web/diandian/get/?ref=gh-xiaohongshu-api) | Get Diandian’s web answer on Xiaohongshu with the titles and snippets of its sources. Options include full or mention-only screenshots. | From $0.25356, at most $0.27648 with every option | `xiaohongshu.web.diandian.get` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-xiaohongshu-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/xiaohongshu/notes/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.xiaohongshu.notes.search(query="咖啡")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch creators, keywords and notes on Xiaohongshu every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Find recent Xiaohongshu notes that review sunscreen and sum up what people complain about." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a Xiaohongshu (RedNote) account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**Does Xiaohongshu have an official API for notes and comments?**

[Xiaohongshu's open platform](https://open.xiaohongshu.com/api/doc/listNew) is for e-commerce: orders, products, inventory and logistics of a shop. None of its documents covers notes, comments or search. DataXAPI reads public notes, comments and accounts by keyword, ID or link.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 f0fd0221c62c6da0、价格版本 149；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-xiaohongshu-api) 为准。</sub>
