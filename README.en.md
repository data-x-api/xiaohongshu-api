# Xiaohongshu (RedNote) API: search notes, read comments, creators, PGY rates and keyword index

English | [简体中文](README.md)

The Xiaohongshu (RedNote) API from DataXAPI searches notes by keyword and reads notes, comments, accounts, topics and trends as JSON. It also covers shop products and PGY (蒲公英) creator rates, audiences and keyword index. There are 42 endpoints from $0.015 a call, and you need no RedNote account, Chinese phone number or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-xiaohongshu-api) ($0.10 of free trial credit, up to 6 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-xiaohongshu-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-xiaohongshu-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search notes by keyword, latest or most liked first | [`xiaohongshu.notes.search`](https://dataxapi.com/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | $0.02 a call | [Read](https://dataxapi.com/guides/xiaohongshu-search-export-notes/) |
| Export the comments under a note | [`xiaohongshu.notes.comments.list`](https://dataxapi.com/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | $0.02 a call | [Read](https://dataxapi.com/guides/xiaohongshu-note-comments/) |
| Read one note from its link | [`xiaohongshu.notes.get`](https://dataxapi.com/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | $0.02 a call | [Read](https://dataxapi.com/guides/xiaohongshu-api-python/) |
| Every note of a creator | [`xiaohongshu.users.notes.list`](https://dataxapi.com/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | $0.02 a call |  |
| A creator's rates and audience on PGY (蒲公英) | [`xiaohongshu.pgy.creators.get`](https://dataxapi.com/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | $0.04 a call | [Read](https://dataxapi.com/guides/xiaohongshu-pgy-creator-rates/) |
| Search index of a keyword, day by day | [`xiaohongshu.pgy.keywords.history`](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | $0.04 a call | [Read](https://dataxapi.com/guides/xiaohongshu-pgy-keywords/) |
| What is said in a video note | [`xiaohongshu.videos.transcript.get`](https://dataxapi.com/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | $0.02 a call, plus $0.0038 a minute of video |  |
| Creator inspiration (hot_search suspended) | [`xiaohongshu.trends.list`](https://dataxapi.com/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | $0.02 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-xiaohongshu-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> Find recent Xiaohongshu notes that review sunscreen, list the ten most liked, and read the comments on the first.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [Xiaohongshu (RedNote) comment export](https://dataxapi.com/tools/xiaohongshu-comment-export/?ref=gh-xiaohongshu-api): the first 20
- [Xiaohongshu creator notes export](https://dataxapi.com/tools/xiaohongshu-creator-notes-export/?ref=gh-xiaohongshu-api): the latest 20

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-xiaohongshu-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-xiaohongshu-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Xiaohongshu note search: $0.02 a call
curl -G "https://api.dataxapi.com/v1/xiaohongshu/notes/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.xiaohongshu.notes.search(query="咖啡")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

To watch creators, keywords and notes on Xiaohongshu every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## Which new brand mentions on Douyin and RedNote should I open first?

On Dec 26, 2026 we used DataXAPI to search for 瑞幸咖啡 (Luckin Coffee) over the past week, newest first. One page of `douyin.videos.search` and one of `xiaohongshu.notes.search` cost $0.02 each. Deduplicating by platform and post ID left 6 Douyin videos and 20 RedNote posts with timestamps, engagement and original links. We spent $0.04, the cap for this run.

Rank each platform separately by likes plus comments, then open the top two to check relevance. Links are masked here. The script prints the table to your terminal and saves no posts.

| Platform | Posted UTC | Likes | Comments | Link |
| --- | --- | --- | --- | --- |
| Douyin | 12-25 08:22 | 532 | 53 | A |
| Douyin | 12-25 09:01 | 9 | 2 | B |
| RedNote | 12-26 01:52 | 9 | 8 | C |
| RedNote | 12-25 23:05 | 7 | 0 | D |

Use Python 3.9+ and set `DATAXAPI_API_KEY`. Run `git clone https://github.com/data-x-api/douyin-api.git` once and work from the `douyin-api` directory. Omit `--yes` for a free estimate.

Substitute your own brand and rerun the command yourself next week. These one-page samples can overlap. Don’t use them to estimate total mentions or share of voice.

`python3 examples/brand_week.py "瑞幸咖啡" --english --yes`

Ask your AI “Use DataXAPI to search one page per platform for this brand on Douyin and RedNote over the past week. Deduplicate by platform and ID. Show the top two by likes plus comments on each with timestamps and links. Save no posts. Spend up to $0.04.”

## What you get

A real call of 2026-12-25, `xiaohongshu.notes.search` with `query=露营装备`, `sort=popular`: 18 items for $0.02. Some of them:

| Content | Published | Likes | Comments | Saves | Shares |
|---|---|---:|---:|---:|---:|
| 女生雨天一个人电车&车尾帐露营⛺ | 2026-10-30 | 3507 | 62 | 1560 | 140 |
| 露营新手收藏✅一篇看懂7种热门帐篷 | 2026-11-26 | 2290 | 13 | 1941 | 86 |
| 99%新手绕不过的UL超轻徒步露营⛺️装备推荐 | 2023-06-27 | 2013 | 139 | 1993 | 118 |
| 露营野炊装备清单（最全版） | 2026-09-04 | 1871 | 38 | 2058 | 730 |
| 春天就要去露营⛺️烧烤 | 2026-04-20 | 1513 | 406 | 905 | 292 |

Fields of each item: `id`, `url`, `type`, `title`, `text`, `published_at`, `author.id`, `author.username`, `author.name`, `author.avatar_url`, `metrics.likes`, `metrics.comments`, `metrics.shares`, `metrics.favorites`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 42 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Notes | [Xiaohongshu note search](https://dataxapi.com/apis/xiaohongshu/notes/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu notes by terms: title, text, author, engagement counts, images, and a link that opens. Each says whether it is a brand partnership note on record. By relevance, newest, most liked, most commented or most saved; video or image notes only; published in the last day, week or half year. | $0.02 a call | `xiaohongshu.notes.search` |
| Notes | [Xiaohongshu note detail](https://dataxapi.com/apis/xiaohongshu/notes/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu note by ID or link: title, text, author, engagement counts, images. It also says whether it is a brand partnership note on record. | $0.02 a call | `xiaohongshu.notes.get` |
| Notes | [Xiaohongshu note comments](https://dataxapi.com/apis/xiaohongshu/notes/comments/list/?ref=gh-xiaohongshu-api) | Get a page of top-level comments on a Xiaohongshu note by ID or link, newest first or hottest first: text, commenter, likes, reply count, time posted. | $0.02 a call | `xiaohongshu.notes.comments.list` |
| Notes | [RedNote (Xiaohongshu) image downloader, originals and live photos](https://dataxapi.com/apis/xiaohongshu/notes/media/get/?ref=gh-xiaohongshu-api) | Give a RedNote (Xiaohongshu) image note by ID, link or share text and get each picture's address without watermark, at the largest size the platform keeps, with its width, height and format, and for a live photo the address of its video. The addresses need no headers; once they expire, another call gives new ones. Image notes only; a video note's files are xiaohongshu.videos.media.get's. | $0.02 a call | `xiaohongshu.notes.media.get` |
| Notes | [Xiaohongshu breakout notes by small creators](https://dataxapi.com/apis/xiaohongshu/notes/breakout/list/?ref=gh-xiaohongshu-api) | Get up to 50 breakout notes by smaller creators with follower counts, engagement, likes and saves. Yesterday’s chart updates daily at 18:00 UTC+8. Covers the past 30 days. | $0.015 a call | `xiaohongshu.notes.breakout.list` |
| Videos | [Xiaohongshu video note with its video and subtitles](https://dataxapi.com/apis/xiaohongshu/videos/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu video note by ID or link: title, text, author, engagement counts, plus the video file's address, its length, its cover, the Chinese subtitles the platform made (SRT, usable as a transcript) and whether it is a brand partnership note on record. Video notes only; an image note is the note detail's. | $0.02 a call | `xiaohongshu.videos.get` |
| Videos | [Xiaohongshu video transcript (video to text)](https://dataxapi.com/apis/xiaohongshu/videos/transcript/get/?ref=gh-xiaohongshu-api) | Give a Xiaohongshu video note's link, share text or ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the title, author and length; the platform's own subtitles where it made them, the speech recognised where it did not, and speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised (not when the platform's subtitles are used). A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.02 a call, plus $0.0038 a minute of video | `xiaohongshu.videos.transcript.get` |
| Videos | [RedNote (Xiaohongshu) video downloader](https://dataxapi.com/apis/xiaohongshu/videos/media/get/?ref=gh-xiaohongshu-api) | Give a RedNote (Xiaohongshu) video note by ID, link or share text and get the address of every file of its video, without watermark: each quality in each codec (H.264, H.265 and the like) with its width, height, bit rate and size and backup addresses, the cover, and the subtitle files the platform made (SRT, by language). The addresses need no headers; once one stops working, another call gives new ones. Video notes only; an image note's pictures are xiaohongshu.notes.media.get's. | $0.02 a call | `xiaohongshu.videos.media.get` |
| Accounts | [Xiaohongshu user notes](https://dataxapi.com/apis/xiaohongshu/users/notes/list/?ref=gh-xiaohongshu-api) | Get a page of the notes a Xiaohongshu account posted, by user ID or profile link: title, text, engagement counts, images, whether pinned. | $0.02 a call | `xiaohongshu.users.notes.list` |
| Accounts | [Xiaohongshu user profile](https://dataxapi.com/apis/xiaohongshu/users/get/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu account by user ID or profile link: name, handle, bio, follower, following and note counts, verification, and the gender and region its profile shows. | $0.02 a call | `xiaohongshu.users.get` |
| Accounts | [Xiaohongshu user search](https://dataxapi.com/apis/xiaohongshu/users/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu accounts by terms: user ID, handle, name, avatar, verification. | $0.02 a call | `xiaohongshu.users.search` |
| Comments | [Xiaohongshu comment replies](https://dataxapi.com/apis/xiaohongshu/comments/replies/list/?ref=gh-xiaohongshu-api) | Get a page of replies to a Xiaohongshu comment, by the comment's ID and its note's ID: text, replier, likes, time posted, which comment it answers. | $0.02 a call | `xiaohongshu.comments.replies.list` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY keyword search index](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/history/?ref=gh-xiaohongshu-api) | Get a keyword's day-by-day search index on Xiaohongshu over about the last three months, from the platform's creator marketplace, with each day's notes about the keyword and how often they were shown, read and engaged with. The platform sets the period; it cannot be chosen. The search index is the platform's index, not a count of searches; days are calendar days in China time (UTC+8). | $0.04 a call | `xiaohongshu.pgy.keywords.history` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY related keywords](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/related/?ref=gh-xiaohongshu-api) | Get what people search on Xiaohongshu before and after a keyword, from the platform's creator marketplace, each with its place by relevance, its search index, the notes about it and their reads: for expanding a seed keyword. The search index is the platform's index, not a count of searches; for a word the platform gives no figures for, these are null. | $0.04 a call | `xiaohongshu.pgy.keywords.related` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator detail](https://dataxapi.com/apis/xiaohongshu/pgy/creators/get/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's profile on PGY by creator ID: name, handle, location, content categories, followers, and in the full view what an image note and a video note cost, the least a note costs and whether each is open, sponsored notes in all and in the last 30 days, median reads and interactions, gender, content and persona tags, industries worked with, the agency (MCN) and likes and saves in all. | $0.04 a call | `xiaohongshu.pgy.creators.get` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator search](https://dataxapi.com/apis/xiaohongshu/pgy/creators/search/?ref=gh-xiaohongshu-api) | Find Xiaohongshu creators on PGY by search terms, by the filters of PGY's creator square, or both: followers, the price of a sponsored note, estimated CPM, median reads and interactions of everyday and sponsored notes, image or video creators, content category, content feature, persona, where they are, gender, followers' gender and age, industry worked with lately; leaving out the inactive and those losing followers; ordered by followers, price, reads, interactions, shop visits, cost per read, invitations answered, growth, completion and more. Each with creator ID, name, handle, location, content categories and followers, and in the full view prices and medians. A search goes as far as its first 5,000 creators. The creator ID the other PGY endpoints take comes from here. | $0.04 a call | `xiaohongshu.pgy.creators.search` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator audience profile](https://dataxapi.com/apis/xiaohongshu/pgy/creators/audience/get/?ref=gh-xiaohongshu-api) | Get who follows a Xiaohongshu creator, by PGY creator ID: the share of each segment by gender, age, province, city, interest and device, and the day the figures are of. | $0.04 a call | `xiaohongshu.pgy.creators.audience.get` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator metrics](https://dataxapi.com/apis/xiaohongshu/pgy/creators/metrics/?ref=gh-xiaohongshu-api) | Get how a Xiaohongshu creator's everyday or sponsored notes did over the last 30 or 90 days, by PGY creator ID: notes and video notes, median impressions, reads, interactions and follows, engagement and completion ratios, the share of notes past 100 and 1,000 likes, the standing among comparable creators, and the share of impressions and reads from the explore feed, search, the following feed and other entry points. The full view adds each note's impressions, reads and interactions and how far each is above the median, and long-term notes (published about half a year back): their recent and long-term reads and where those came from. | $0.04 a call | `xiaohongshu.pgy.creators.metrics` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator notes](https://dataxapi.com/apis/xiaohongshu/pgy/creators/notes/list/?ref=gh-xiaohongshu-api) | Get a page of a Xiaohongshu creator's notes by PGY creator ID (PGY's note cases), with the figures PGY gives for each: reads, likes, saves, shop visitors, whether it was sponsored and for which brand, and whether paid promotion sent it traffic. Sponsored, cross-domain sponsored, image or video notes alone; newest, most read or most engaged first; by content feature or category; reads of organic traffic alone. | $0.04 a call | `xiaohongshu.pgy.creators.notes.list` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator follower history](https://dataxapi.com/apis/xiaohongshu/pgy/creators/followers/history/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's follower count for each of the last 30 or 60 days, by PGY creator ID, with the net gain over the period and that gain as a share. Shows whether a creator is growing, or lost or bought followers all at once. | $0.04 a call | `xiaohongshu.pgy.creators.followers.history` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY similar creators](https://dataxapi.com/apis/xiaohongshu/pgy/creators/related/?ref=gh-xiaohongshu-api) | Give a PGY creator ID and get the Xiaohongshu creators PGY recommends as similar: creator ID, name, handle, location, content categories, followers, and in the full view what a note with them costs and median reads and interactions. Four a call (PGY shows four a page), usually a handful to a few dozen in all, page by page. | $0.04 a call | `xiaohongshu.pgy.creators.related` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY trending notes](https://dataxapi.com/apis/xiaohongshu/pgy/notes/trending/?ref=gh-xiaohongshu-api) | Get the trending notes of PGY's content square: eight boards such as Xiaohongshu hot, product seeding, e-commerce promotion and PGY sponsored, the whole board or the notes about some words, over the last 3, 7, 14 or 30 days, image or video notes only if wanted. Each note with its title, time published, reads, likes, saves, comments and pictures, and the creator's ID, name and followers. No ID needed: a way to find what is working and what to post about. | $0.04 a call | `xiaohongshu.pgy.notes.trending` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator costs and data summary](https://dataxapi.com/apis/xiaohongshu/pgy/creators/costs/metrics/?ref=gh-xiaohongshu-api) | Get what a Xiaohongshu creator is expected to cost, by PGY creator ID: the estimated CPM, cost per interaction, cost per read and cost per shop visitor of an image note and of a video note, each with the share of comparable creators it beats; the median impressions, reads, interactions and shop visitors of a note, follower growth and notes published over 30 days, the share of invitations answered within 48 hours and the "easy to reach" mark, active days of the last 7 and the "active" mark, the strength PGY marks, the content mix and the industries worked with. Of everyday or of sponsored notes. | $0.04 a call | `xiaohongshu.pgy.creators.costs.metrics` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator follower summary](https://dataxapi.com/apis/xiaohongshu/pgy/creators/followers/metrics/?ref=gh-xiaohongshu-api) | Get how much a Xiaohongshu creator's followers are worth, by PGY creator ID: followers and the net gain over 30 days, how many are active, engaged, reading and buying, each as a share of all followers and against comparable creators. Shows whether the followers really read and buy. | $0.04 a call | `xiaohongshu.pgy.creators.followers.metrics` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY creator core figures history](https://dataxapi.com/apis/xiaohongshu/pgy/creators/costs/history/?ref=gh-xiaohongshu-api) | Get a Xiaohongshu creator's core figures for each of the last 30 or 90 days, by PGY creator ID: CPM, CPE (cost per interaction), CPV (cost per read), cost per shop visitor, and the median impressions, reads, interactions and shop visitors of a note, with the same figures for the whole period. Of everyday or of sponsored notes: shows whether a creator is getting better or worse value. | $0.04 a call | `xiaohongshu.pgy.creators.costs.history` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY note metrics](https://dataxapi.com/apis/xiaohongshu/pgy/notes/get/?ref=gh-xiaohongshu-api) | Get the figures PGY shows a brand for one Xiaohongshu note, by note ID: impressions, reads, likes, saves, comments, shares and the follows it brought, the brand it was reported for, the click-through band of the brand's components (comment area, text, bottom), and its title, text, pictures, time published and creator ID. For closing a sponsored note's campaign and checking what a creator delivered. PGY keeps figures for its creators' notes only; a note it has none for (such as a brand's own) is a 404. | $0.04 a call | `xiaohongshu.pgy.notes.get` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY content search](https://dataxapi.com/apis/xiaohongshu/pgy/posts/search/?ref=gh-xiaohongshu-api) | Search the notes in Xiaohongshu's PGY (蒲公英) content square: title, type, date, reads and saves. | $0.035 a call | `xiaohongshu.pgy.posts.search` |
| PGY creator marketplace and keyword index | [Xiaohongshu PGY keyword overview](https://dataxapi.com/apis/xiaohongshu/pgy/keywords/metrics/?ref=gh-xiaohongshu-api) | Read search interest, searchers, note counts, impressions, reads and 30-day changes for one term. | $0.045 a call | `xiaohongshu.pgy.keywords.metrics` |
| PGY creator marketplace and keyword index | [Xiaohongshu livestream buyer search](https://dataxapi.com/apis/xiaohongshu/pgy/live_creators/search/?ref=gh-xiaohongshu-api) | Find up to 20 live shopping hosts per page with schedules, bookings, product slots and commissions. | $0.045 a call | `xiaohongshu.pgy.live_creators.search` |
| Trends and hot lists | [Xiaohongshu trends](https://dataxapi.com/apis/xiaohongshu/trends/list/?ref=gh-xiaohongshu-api) | Get the hot topics Xiaohongshu suggests to creators: name and the platform's heat score. The hot_search list is suspended. | $0.02 a call | `xiaohongshu.trends.list` |
| Shop products | [Xiaohongshu product search](https://dataxapi.com/apis/xiaohongshu/shop/products/search/?ref=gh-xiaohongshu-api) | Search the products of Xiaohongshu's shop by terms: title, current and original price in yuan, units sold, picture, shop. What is seen is the shop of the app's version for a region abroad (the region may differ from one call to the next): promotions and whether an item can be bought may not be what a user in China sees. | $0.02 a call | `xiaohongshu.shop.products.search` |
| Shop products | [Xiaohongshu product detail](https://dataxapi.com/apis/xiaohongshu/shop/products/get/?ref=gh-xiaohongshu-api) | Get a product of Xiaohongshu's shop by its ID: title, current and original price in yuan, pictures, rating, reviews, shop. What is seen is the product's page in the app's version for a region abroad (the region may differ from one call to the next): promotions and whether it can be bought may not be what a user in China sees. | $0.02 a call | `xiaohongshu.shop.products.get` |
| Shop products | [Xiaohongshu product reviews](https://dataxapi.com/apis/xiaohongshu/shop/products/reviews/list/?ref=gh-xiaohongshu-api) | Get the first page of buyers' reviews of a product of Xiaohongshu's shop by the product's ID: text, rating, variant bought, pictures, likes. | $0.02 a call | `xiaohongshu.shop.products.reviews.list` |
| Shop products | [Xiaohongshu storefront profile](https://dataxapi.com/apis/xiaohongshu/shop/sellers/get/?ref=gh-xiaohongshu-api) | Get the shop name, lifetime units sold, followers and rating using shop.id. | $0.045 a call | `xiaohongshu.shop.sellers.get` |
| Shop products | [Xiaohongshu shop inventory](https://dataxapi.com/apis/xiaohongshu/shop/sellers/products/list/?ref=gh-xiaohongshu-api) | List a shop’s SPUs, SKUs, sales and prices before and after coupons in default order. | $0.045 a call | `xiaohongshu.shop.sellers.products.list` |
| Images | [Xiaohongshu image search](https://dataxapi.com/apis/xiaohongshu/images/search/?ref=gh-xiaohongshu-api) | Search Xiaohongshu pictures by terms, a page at a time; each result is one picture with the note it belongs to: the picture's address, the note's title, text, author, likes, comments, saves and shares. Shares are not given here (they always read 0, so they are left out); xiaohongshu.notes.get gives a note's shares. | $0.02 a call | `xiaohongshu.images.search` |
| Topics | [Xiaohongshu topic notes](https://dataxapi.com/apis/xiaohongshu/topics/notes/list/?ref=gh-xiaohongshu-api) | Get the trending notes under a Xiaohongshu topic by its page ID: title, text, author, engagement counts, images, hashtags. | $0.02 a call | `xiaohongshu.topics.notes.list` |
| Topics | [Xiaohongshu topic detail](https://dataxapi.com/apis/xiaohongshu/topics/get/?ref=gh-xiaohongshu-api) | Get one Xiaohongshu topic by its page ID: name, description, views, the discussion count the page shows, share link. | $0.02 a call | `xiaohongshu.topics.get` |
| Search keywords | [Xiaohongshu search suggestions](https://dataxapi.com/apis/xiaohongshu/keywords/related/?ref=gh-xiaohongshu-api) | Get the suggestions Xiaohongshu's search box lists as a keyword is typed into it (autocomplete), in the order it lists them, about 10 at a time. The words and their places only, with no index. | $0.02 a call | `xiaohongshu.keywords.related` |
| Diandian answers (API) | [Xiaohongshu Diandian answers](https://dataxapi.com/apis/xiaohongshu/diandian/get/?ref=gh-xiaohongshu-api) | Send a question to Diandian, Xiaohongshu's AI assistant, on the web and get the answer and the notes it cites. Official share links are included when available. | $0.12684 a call | `xiaohongshu.diandian.get` |
| Diandian answers (app) | [Xiaohongshu Diandian app answers](https://dataxapi.com/apis/xiaohongshu/app/diandian/get/?ref=gh-xiaohongshu-api) | Send a question to Diandian, Xiaohongshu's AI assistant, in its app and get the answer and the notes it cites. Options include full or mention-only screenshots. Collected while signed in. Account history may affect the answer. | From $0.25356, at most $0.27648 with every option | `xiaohongshu.app.diandian.get` |
| Diandian answers (web) | [Xiaohongshu Diandian web answers with screenshots](https://dataxapi.com/apis/xiaohongshu/web/diandian/get/?ref=gh-xiaohongshu-api) | Get Diandian’s web answer on Xiaohongshu with the titles and snippets of its sources. Options include full or mention-only screenshots. | From $0.25356, at most $0.27648 with every option | `xiaohongshu.web.diandian.get` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

Then ask in plain words, for example: "Find recent Xiaohongshu notes that review sunscreen, list the ten most liked, and read the comments on the first." Your AI can look up endpoints and prices free before it spends anything.

## Questions

### Do I need a Xiaohongshu (RedNote) account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### Does Xiaohongshu have an official API for notes and comments?

[Xiaohongshu's open platform](https://open.xiaohongshu.com/api/doc/listNew) is for e-commerce: orders, products, inventory and logistics of a shop. None of its documents covers notes, comments or search. DataXAPI reads public notes, comments and accounts by keyword, ID or link.

### How do I collect Xiaohongshu data? The official back ends, plugins, scrapers and data APIs

5 ways, depending on whose data you want and how much: your own account's numbers are in Xiaohongshu's creator platform, and a campaign's sponsored notes in PGY (蒲公英); for other people's public notes, comments and creators, copy a few dozen by hand or with a plugin, and for many, or on a schedule, write a scraper or use a data API. With DataXAPI a note search is $0.02 (about 20 notes a page), with no Xiaohongshu account of yours. DataXAPI reads Xiaohongshu (RedNote) with 40+ endpoints, from $0.015 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/how-to-collect-xiaohongshu-data/?ref=gh-xiaohongshu-api

### Which Xiaohongshu data API? The official platform, third-party APIs or your own scraper

Xiaohongshu's open platform currently opens only basic user information; reading notes is listed as planned. So for public notes and comments there are two ways: scrape them yourself, or use a third-party API. DataXAPI has Xiaohongshu endpoints on one key, with no account or cookie of yours. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/best-xiaohongshu-data-api/?ref=gh-xiaohongshu-api

### xiaohongshu-mcp keeps losing its login: is there a Xiaohongshu MCP that needs no login?

Yes, if you only need to read. xiaohongshu-mcp works through your own account, so it drops when its cookies expire or when you log in to that account on another web page. DataXAPI's MCP server reads public notes and comments on a key, with no account or cookie of yours, from $0.02 a call. It cannot post, like or comment. DataXAPI reads Xiaohongshu (RedNote) with 40+ endpoints, from $0.015 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/xiaohongshu-mcp-without-login/?ref=gh-xiaohongshu-api

### How do Claude Code, Cursor and Codex read Xiaohongshu without cookies?

From $0.02 a call, with no account or cookie of yours: connect DataXAPI's MCP server by pasting one sentence with your key into the agent, and it sets itself up. Then ask in plain words, and it searches notes and reads comments on that key. DataXAPI reads Xiaohongshu (RedNote) with 40+ endpoints, from $0.015 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/claude-code-cursor-codex-read-xiaohongshu/?ref=gh-xiaohongshu-api

### How do I check Xiaohongshu note search rankings in bulk?

Call xiaohongshu.notes.search for each keyword and find your note's ID in the results: its place in the list is its place for that search. A page is about 20 notes at $0.02, so 30 keywords checked once a day come to $4.2 a week for the top 20. DataXAPI reads Xiaohongshu (RedNote) with 40+ endpoints, from $0.015 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/xiaohongshu-search-rank-tracking/?ref=gh-xiaohongshu-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): transcripts of YouTube, TikTok and Chinese videos in bulk
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive): the hot search lists of Weibo, Douyin, Zhihu, Bilibili and Kuaishou, archived every day, free to download
- [xiaohongshu-mcp-no-login](https://github.com/data-x-api/xiaohongshu-mcp-no-login): a Xiaohongshu (RedNote) MCP server that needs no login
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login): a WeChat Official Accounts MCP server that needs no login
- [xiaohongshu-douyin-influencer-rates](https://github.com/data-x-api/xiaohongshu-douyin-influencer-rates): find RedNote and Douyin influencers with their rates, to CSV
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder): viral videos in any niche from creators with few followers, ranked by outlier score
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog b69f90945cac4a0f, price book 202; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-xiaohongshu-api) has the current ones.</sub>
