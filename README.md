[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/hridaydutta123/awesome-twitter-tools) [![Join the chat at https://gitter.im/awesome-twitter-tools/Lobby](https://badges.gitter.im/awesome-twitter-tools/Lobby.svg)](https://gitter.im/awesome-twitter-tools/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) [![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/hridaydutta123/awesome-twitter-tools/issues) [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.me/hridaydutta123) [![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.1297511.svg)](https://zenodo.org/record/1297511) <img src="https://img.shields.io/badge/stars-150+-blue.svg"/>&nbsp;<img src="https://img.shields.io/badge/fork-25%2B-blue.svg"/>


<!-- Head -->
# Awesome Twitter Tools
A curated list of awesome Twitter tools, libraries and resources.

This is a work in progress, so if you know of Twitter tools that are not mentioned here, please do a PR!

## Contents

- [Star History](#star-history)
- [Citation](#citation)
- [Tools](#tools)
- [Browser Extensions](#browser-extensions)
- [Research Papers](#research-papers)
  - [Sentiment Analysis](#sentiment-analysis)
  - [Anomaly, Fraud and Spam Detection](#anomaly-fraud-and-spam-detection)
  - [Event Detection](#event-detection)
  - [Stock Market Prediction](#stock-market-prediction)
  - [User Behaviour and Network Analysis](#user-behaviour-and-network-analysis)
- [Datasets](#datasets)
- [Twitter Lists](#twitter-lists)
- [Pairing with GetXAPI for Cheaper Read Operations (Optional)](#pairing-with-getxapi-for-cheaper-read-operations-optional)
- [License](#license)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=hridaydutta123/awesome-twitter-tools&type=Date)](https://star-history.com/#hridaydutta123/awesome-twitter-tools&Date)


## Citation
Please cite this repository as:
```
@software{hridoy_sankar_dutta_2018_1297511,
  author       = {Hridoy Sankar Dutta and
                  Pranay Mukherjee},
  title        = {hridaydutta123/awesome-twitter-tools v1.0},
  month        = jun,
  year         = 2018,
  publisher    = {Zenodo},
  version      = {v1.0},
  doi          = {10.5281/zenodo.1297511},
  url          = {https://doi.org/10.5281/zenodo.1297511}
}
```
<!-- Tools -->
## Tools

- [ScrapingRabbit Twitter (X) Profile Viewer](https://scrapingrabbit.com/free-tools/twitter-profile-viewer) - Free web tool: followers, following, bio, join date and the 20 latest posts of a public X profile, with CSV download. No X account or sign-up needed. The same data is in the ScrapingRabbit API and MCP server (10 credits a call, 1,000 free credits).
- [Xanguard](https://xanguard.tech) - Real-time X (Twitter) WebSocket and REST API for tweets, deleted posts, follow events, profile updates, image OCR, reconnect replay, and drop-in twitterapi.io compatibility, plus sub-second Telegram alert bots. Flat-rate plans from $49/month with live hourly speed telemetry.
- [XCROP](https://xcrop.io) - X/Twitter data API with 58 REST endpoints for profiles, tweets, search, followers, trends and posting, plus interaction checks. Free tier with 10,000 credits a month, credit-based pricing charged per result, and official SDKs for JavaScript, Python and Go.
- [Transformer.gg](https://transformer.gg/?utm_source=github-awesome-twitter-tools&utm_medium=referral&utm_campaign=backlinks&utm_content=listing) - Marketplace for paid sponsored posts on X. Brands find creators, send offers and track each post; creators see the value of one sponsored post on their account. Free to join, 20% fee on paid offers, with an MCP server for AI agents.
- [Overdrive Lab Agent](https://overdrivelab.com/agents) - Draft, review and schedule posts for connected X accounts from a compatible AI app. The hosted plan costs $24.99 per brand per month after a seven-day trial that requires a card.
- [Statuz](https://statuz.app) - Schedule and publish posts and threads to X, Bluesky, Mastodon, LinkedIn and Reddit from a Mac app, a CLI or an AI agent over MCP. Free on your own computer, with your own X developer app.
- [WakeMark](https://wakemark.app) - AI-organized X/Twitter bookmarks with chat/MCP search and email digests.
- [Sorsa API](https://docs.sorsa.io) - A real-time X (Twitter) data API providing tweets, profiles, search, communities and verification. Up to 50x cheaper than the official X API.
- [TwitterAPI.io](https://twitterapi.io) - Real-time X (Twitter) data API providing tweets, profiles, search, and user lookups. Pay-as-you-go from $0.15 per 1K tweets, sub-500ms latency, 1000+ req/sec.
- [TweetAPI](https://tweetapi.com) - Third-party Twitter API for public posts, profiles, followers, search, and account workflows, with REST, Node/Python SDKs, and hosted MCP for read-only agent access. Start with 100 free requests; paid plans from $17/month.
- [TwittrAPI](https://www.twittrapi.com) - REST API for public X (Twitter) data: profiles, tweets, replies, search with X operators, followers, lists, communities and trends. Pay per call from $0.065 per 1,000 calls, no X developer account. MCP server, n8n node and SDKs for Python, Node.js and Go.
- [TwitterAPIs](https://www.twitterapis.com) - Pay-per-call X/Twitter data API with 112 endpoints (tweet search, profiles, followers, timelines, posting, DMs) behind one API key: $0.0008 a call, about 20 tweets per read, no X developer account; ships an open-source MCP server for agents.
- [xdataapi.io](https://xdataapi.io) - Read-only X (Twitter) data API: profiles, tweets, threads, replies, followers and search with x.com operators. One credit per item, from $0.06 per 1,000, 5,000 free credits, credits never expire. Hosted MCP server, OpenAPI 3.1, TypeScript and Python SDKs.
- [LurkAPI](https://lurkapi.com/docs/twitter) - REST API and MCP server for public X (Twitter) data without an X developer account: one tweet with its likes, views and media, a profile with exact follower counts, and an account's recent tweets, as JSON. 1 credit a call, from $0.45 per 1,000 calls; 100 free credits to start.
- [Social Fetch](https://www.socialfetch.dev) - Pay as you go API for public X (Twitter) profiles, posts and search results as JSON, with a hosted MCP server for AI agents. The same API also covers TikTok, Instagram, YouTube, Reddit and LinkedIn. 100 free credits on signup, no card.
- [SocialToAI](https://socialtoai.com) - X (Twitter) posts, replies, profiles and search results an AI assistant can read over a remote MCP server or the REST API, as part of 18 platforms it covers. Sign in with email, no X developer account; 100 free credits to start, failed calls cost nothing.
- [Desearch](https://www.desearch.ai/twitter-api?utm_source=awesome-twitter-tools&utm_medium=referral&utm_campaign=listing) - Search APIs for developers and AI agents. X Search finds posts by keyword, user and date, plus replies, retweeters and trends; Search returns ranked web pages; People Search and Company Search find people and companies that match a description.
- [SocialScrape](https://socialscrape.dev/twitter-api) - API for X (Twitter) profiles, posts, communities and video transcripts as JSON, without an X developer account. The same key covers 28 other social platforms. 100 free credits on signup, no card.
- [Twitee](https://twitee.co/twitter-video-downloader) - Free Twitter video downloader for public X posts. Paste a post URL to download Twitter video and GIF files without an account or sign-in.
- [Blipbird](https://blipbird.com/) - Search public X posts and read timelines through a REST API. Test keys return synthetic data for checking integrations before making paid requests.
- [TwitterGIF](https://twittergif.com/twitter-gif-downloader) - Save the MP4 from a public X post or convert it to an animated GIF in the browser. Five free GIF conversions per day.
- [Tweepy](https://github.com/tweepy/tweepy) - An easy-to-use Python library for accessing the Twitter API.
- [Twython](https://github.com/ryanmcgrath/twython) - Actively maintained, pure Python wrapper for the Twitter API.
- [TwitterAPI](https://github.com/geduldig/TwitterAPI) - Minimal python wrapper for Twitter's REST and Streaming APIs.
- [python-twitter](https://github.com/bear/python-twitter) - A Python wrapper around the Twitter API.
- [python-twitter-v2](https://github.com/sns-sdks/python-twitter) - A simple Python wrapper for Twitter API v2 sparkles cake sparkles.
- [birdy](https://github.com/inueni/birdy) - A super awesome Twitter API client for Python.
- [ParallelTweepy](https://github.com/uditarora/ParallelTweepy) - A parallel task scheduler for Tweepy.
- [wp-twitter-tools](https://github.com/crowdfavorite/wp-twitter-tools) - A plugin that creates a complete integration between your WordPress blog and your Twitter account.
- [QuickTwit](https://quicktwit.com/) - A tool to show trends in topics, and the ones originating from selective twitter accounts.
- [t](https://github.com/sferik/t) - A command-line power tool for Twitter.
- [TwiFlux](https://twiflux.com/) - Free browser-based Twitter/X utilities for downloading, converting, and exporting tweets and threads to formats like JSON, CSV, Markdown, HTML, PDF, and TXT, plus media download and search tools.
- [SpokesX Video & Caption Specs Checker](https://www.spokesx.com/tools/short-form-video-specs-checker) - Free browser-based preflight checker for X (Twitter), TikTok, Reels, and Shorts video aspect ratios, safe zones, bitrates, and WebVTT/SRT caption readability. No signup or file upload.
- [twitter-followers](https://github.com/ConradIrwin/twitter-followers) - A tool to download all a user's twitter followers.
- [twitter-leaderboard](https://github.com/twitterdev/twitter-leaderboard) - Tool to do engagement-based scoring of Twitter usage based on lists of users.
- [twitter-tap](https://github.com/janezkranjc/twitter-tap) - A python tool for collecting tweets in MongoDB using the search API.
- [twitter-stream-globe](https://github.com/twitterdev/twitter-stream-globe) - A real-time 3D visualization of Tweets around the world. Uses three.js (WebGL), Angular & PubNub.
- [twecoll](https://github.com/jdevoo/twecoll) - Twitter Collection Tool.
- [Coopboost](https://github.com/lambtron/coopboost) - Tool to grow your twitter audience.
- [twitter-stats](https://github.com/eldraco/twitter-stats) - Python tool to get stats about twitter accounts. How stop following you, etc.
- [twarc](https://github.com/DocNow/twarc) - A command line tool (and Python library) for archiving Twitter JSON.
- [ospriet](https://github.com/twitter-archive/ospriet) - An example audience moderation app built on Twitter.
- [tinfoleak](https://github.com/vaguileradiaz/tinfoleak) - The most complete open-source tool for Twitter intelligence analysis.
- [twistorpy](https://github.com/fisadev/twistorpy) - Simple command-line tool / python module that allows you to make a backup of the tweets of a twitter user on a json file.
- [twint](https://github.com/twintproject/twint) - An advanced Twitter scraping & OSINT tool written in Python that doesn't use Twitter's API, allowing you to scrape a user's followers, following, Tweets and more while evading most API limitations.
- [NapoleonCat](https://napoleoncat.com/?utm_campaign=KamilK&utm_content=managing-Twitter-accounts&utm_medium=earned&utm_source=Quora&utm_term=What-are-best-Twitter-automation-tools-2017) - It’s a social media management and analytics tool which supports Twitter and offers many automation solutions for Twitter profiles.
- [The Herd Locker](http://theherdlocker.com/) - 90% of Twitter conversations are noise. Free service tracks audience-selected hashtags filtering out retweets, requotes and people sharing the stuff you've already seen but which is obscured by URL shorteners - highlighting the popular, and leaders who share it early in realtime and as a weekly digest.
- [ExportData](https://www.exportdata.io/) - No-code tool to download Twitter followers & followings, export historical tweets and historical trends.
- [Twitter Purge](https://github.com/wslyvh/twitter-purge) - Automatically deletes old tweets from your timeline to reduce your digital footprint 🧹.
- [Xquik](https://xquik.com) ([Developer skill, MCP server & SDKs](https://github.com/Xquik-dev/x-twitter-scraper)) - Twitter API alternative for tweet search, user tweets, follower export, user lookup, monitors, HMAC webhooks, MCP, SDKs, and write workflows.
- [TweetClaw](https://github.com/Xquik-dev/tweetclaw) - OpenClaw plugin for X/Twitter automation: search tweets, post tweets and replies, export followers, run monitors and webhooks, send DMs, and run giveaway draws through Xquik.
- [tweet.md](https://tweet.md/) - Convert X posts, complete threads, long-form Articles, and profiles to clean, attributed Markdown for AI agents, research, and archives via a URL swap or API.
- [RemoteOpenClaw](https://remoteopenclaw.com) - Open marketplace for AI skills and personas built on OpenClaw.
- [UniStyle](https://unistyle.io) - Convert plain text to 20+ Unicode styles (bold, italic, script, monospace) that paste into tweets and bios where Markdown isn't rendered.
- [Filaxy Herald](https://github.com/othmarodev/filaxy-herald) - Open-source build-in-public bot that drafts posts from your GitHub activity and publishes approved ones to X via the API. You review each draft on Telegram (✅/❌) before it goes out, and a guardrail strips secrets first. Self-hostable, MIT, Node.js.
- [The Free X Growth Course](https://slappost.app/learn/) - Free, no-login course with 5 lessons on growing on X (Twitter): hooks, threads, X's open-source algorithm, replies, and your profile funnel.
- [Encer](https://encer.me/en) - Interactive link-in-bio pages for X creators with polls, messages, giveaways, live updates, and privacy-aware analytics.
- [XTapDown](https://xtapdown.com) - Free X (Twitter) creator toolkit — video/GIF/image downloader, tweet screenshot, thread reader, hook library, engagement calculator, 40-niche hashtag library, best-time-to-post for 16 countries. No signup. Also ships as an MCP server ([xtapdown-mcp](https://github.com/farukkolip/xtapdown-mcp)).
- [X (Twitter) Marketing Skills](https://github.com/sergebulaev/x-skills) - Open-source Claude Code and Codex skill bundle to write tweets and threads with corpus-validated hook formulas, extract hooks from viral tweets, draft replies, and read your niche via Apify. MIT.
- [twitter-archive-viewer](https://github.com/Deviloxide/twitter-archive-viewer) - A lightweight, private viewer for exploring and searching your downloaded Twitter (X) data archives offline.
- [Postel](https://www.postel.app/postel-mcp-server) - Hosted MCP server and Claude plugin to research high-performing X posts, draft tweets and threads in your own voice, and schedule or publish them (also posts to LinkedIn).
- [Cursive Text Generator](https://cursive-text-generator.net/) - Free tool that converts text into Unicode cursive and script letters you can paste into tweets, display names and bios. No signup.
- [twtData](https://twtdata.com/) - Export the followers, following and tweets of public X accounts to CSV (paid per export), plus a dated archive of X trends by country and city: the past week free, older days with a Trend Archive subscription.
- [BulkPublish](https://www.bulkpublish.com) - Schedule, cross-post and analyze X (Twitter) posts and threads alongside 14 other platforms (Bluesky, Threads, LinkedIn, Instagram and more), with a REST API and hosted MCP server for AI agents. Free plan available.
- [XActions](https://github.com/nirholas/XActions) - Open-source X/Twitter automation toolkit with an MCP server for AI agents, CLI, and browser scripts to scrape, follow, unfollow, and monitor accounts without the paid API.
- [Remove Audio Video Compressor for X](https://remove-audio.com/tools/compress-video-for-x) - Free browser-based tool that re-encodes a video to the 1080p H.264 MP4 that X (Twitter) accepts, without uploading the file or signing up.
- [X Vision](https://xvision.lol) - Reply-first growth tool for X: ranks fresh posts from accounts you choose so you can reply early in your own words (it never posts for you), then shows which replies paid off against your own history. Free tools include an AI Slop Score for your posts.
- [Shadowban Radar](https://shadowbanradar.com/) - Free shadowban test for any public Twitter (X) account, with no login or password: 4 checks (search suggestion ban, search ban, ghost ban, reply deboosting), a verdict, and a confidence level for each check.
- [MD2X](https://markdown2x.com/markdown-to-x-articles) - Free, open-source browser tool that converts Markdown into rich text for X (Twitter) Articles, turning code blocks, tables and Mermaid diagrams into pasteable PNG images.
- [XChat Groups Directory](https://xchat.directory/groups) - Free, community-submitted directory of public XChat (X Chat) group links, sorted by topic. No sign-up needed to browse, and anyone can submit a group.
- [Social SDK](https://github.com/opencoredev/social-sdk) - Typed TypeScript client for posting and reading on X (Twitter) and other social platforms, with direct integrations and optional managed backends.
- [X (Twitter) Font Generator by JuzPost](https://www.juzpost.com/tools/x-font-generator) - Free tool that turns text into bold, italic, cursive and fancy Unicode styles that paste into X posts, bios and display names, with a live counter for the 280-character post limit. No signup.
- [CopyStage](https://copystage.com/tools/) - Check weighted X post length and turn a headline and three takeaways into a 1080 × 1440 PNG card in the browser.
- [X (Twitter) Character Counter by JuzPost](https://www.juzpost.com/tools/x-character-counter) - Free 280-limit counter that uses X's weighted rules: every link counts as 23 characters and every emoji as 2. No signup.
- [X Media Checker by JuzPost](https://www.juzpost.com/tools/x-media-checker) - Free browser check of a photo or video's real file type, size, dimensions and duration against X's upload limits before you post. Nothing is uploaded.
- [X (Twitter) Photo Resizer by JuzPost](https://www.juzpost.com/tools/x-photo-resizer) - Free in-browser resizer for exact X sizes: 1500x500 header, 400x400 profile photo and 16:9 post images.

- [XCircle](https://xcircle.me) - Free web tool that turns recent public X (Twitter) interactions into a circle image, with customizable layouts and PNG download. No X sign-in required.
- [Echoly](https://echoly.2cstudio.app) - Schedule X (Twitter) posts and threads alongside Telegram channels, Bluesky, Mastodon and Discord, with a JSON API and a remote MCP server for AI apps. Free plan (30 posts/month, 10 on X); paid plans from $8/month.
- [looot-mentions](https://github.com/loootai/looot-mentions) - Open-source (MIT) brand and keyword listening across X, Reddit, Hacker News, news, YouTube and the web, with sentiment, intent and a daily digest. An alternative to Brand24 and Mention. Live searches need a paid looot API key; a demo mode runs without one.
- [Octopost](https://octopost.ink/?ref=awesome-twitter-tools) - Hosted MCP server and REST API for posting to X from Claude Code, Cursor or a script: native threads, scheduling, a drip queue and a human approval step before anything goes out. Also posts to Bluesky, Mastodon and LinkedIn. Paid, 7-day trial for $1.
- [Sponge Thread Reader](https://sponge.computer/tools/thread-reader) - Free web tool that unrolls an X (Twitter) thread from its link into one page you can copy as Markdown or save as a PDF. Also reads Threads, Bluesky and Hacker News threads. No signup.
- [xdeCocoon](https://xdecocoon.com/en/) - Browse X Articles by topic, read English and Chinese summaries, and compare daily changes in bookmark and view counts.
- [Caption Character Counter](https://bestlatestapps.com/tools/caption-counter/) - Free browser counter for characters, words, hashtags and mentions against the X (Twitter) post limit, with Instagram, TikTok, YouTube and LinkedIn limits side by side. Flags duplicate hashtags. No signup.
- [X Media Downloader](https://spacedownloader.io) - Free web tool that downloads X (Twitter) videos in original quality, Spaces and broadcasts as MP3 (live Spaces are recorded as they air), GIFs as MP4 and full-size images. No account or X login.
- [Groundsocial](https://groundsocial.dev/docs/mcp) - Read-only API and hosted MCP server for public X data: a post with its view count and top replies, profiles and recent timelines, in the shape of X API v2 objects, with one key that also covers Reddit, TikTok, YouTube and 70+ other platforms.
- [FontQuill](https://fontquill.com/) - Free Unicode text style generator for X posts, display names and bios. No signup.
- [X Shadowban Checker by NotPeople](https://notpeople.ai/x-shadowban-checker) - Free logged-out test for any public X (Twitter) account: search ban, reply deboost and reach throttle in one scan, with the signals behind each result. No login.
- [Twitter Stats Checker by NotPeople](https://notpeople.ai/twitter-stats-checker) - Free public stats for any X account: average views and likes per post, engagement rate, posting frequency, best hours and account age. No login.
- [X Advanced Search Builder by NotPeople](https://notpeople.ai/x-advanced-search) - Free form that turns words, accounts, minimum likes, dates and filters into an X search query and a link that opens the results on X. No login.
- [Thread Maker by NotPeople](https://notpeople.ai/thread-maker) - Free browser tool that splits long text into an X thread, keeping every post under 280 by X's weighted count and never cutting a link. No login.
- [X Account Checker by Celebex](https://celebex.notpeople.ai/tools/kol-checker) - Free check of an X account's last 40 posts: median views, share of sponsored posts and signs of bought engagement, before you pay for a post. No signup.
- [Twitter Fake Follower Checker by Celebex](https://celebex.notpeople.ai/tools/fake-follower-checker) - Free check that compares real views per post with follower count and looks for bought likes on any public X account. No signup.
- [SocialMCP](https://getsocialmcp.com) - Let your AI agent (Claude, ChatGPT, Cursor and others) write, schedule and publish X posts and threads, plus LinkedIn posts, on one calendar over a hosted MCP server. No X developer app needed; SDKs, CLI and n8n node. Free plan.
- [Kreatix](https://kreatix.cc) - Schedule X (Twitter) posts for many accounts at once, each with its own caption and time, alongside Instagram, TikTok, YouTube, Facebook, LinkedIn and Pinterest, with a REST API and a hosted MCP server for AI agents. Paid, from $13/month (X capped at 150 posts/month on Starter), 7-day trial.
- [Surfolks](https://surfolks.com) - Follow up to 50 people on X and LinkedIn and read their public posts in one focused feed. Read-only: it never posts, follows or sends messages from your account.
- [PostWharf](https://postwharf.com) - Publish and schedule posts to X from a REST API, a CLI or a hosted MCP server, and send the same post to Instagram, TikTok, LinkedIn, YouTube, Facebook, Threads, Pinterest, Bluesky and Telegram. Returns a delivery receipt for each network: published, retrying or failed, with the reason. Free plan with 20 posts a month, no card; paid plans from $15/month.
- [SocialTap](https://socialtap.dev/apis/x/?ref=oss-awesome-twitter-tools) - API and hosted MCP server for public X data as JSON, without an X developer account: profiles, posts, replies, lists, communities, Spaces and video transcripts. The same key covers TikTok, Instagram, YouTube, Reddit and LinkedIn. Free credits on sign-up, then pay as you go.
- [Chime Scheduler](https://schedule.getchime.co/?utm_source=gh-hridaydutta123-awesome-twitter-tools&utm_medium=directory&utm_campaign=scheduler_listings) - Schedule X (Twitter) posts, threads and polls from ChatGPT, Claude or any MCP app with no monthly fee, where Buffer charges $30 a month, Postiz $29 and Sprout Social $99 (list prices, 1 user, 5 channels, Dec 2026). X posts cost 5 cents, or 75 cents with a link; the 19 other networks, now including TikTok, Facebook Pages, Instagram and Threads, are free.
- [XFeedAPI](https://xfeedapi.com/) - Retrieve the parent posts, direct replies and quotes around a public X post via REST. The hosted MCP server lets you search posts and read X List timelines.
- [X Social Research MCP](https://github.com/siopenany/just-mcps/tree/main/packages/x-social-research-mcp) - Open-source local MCP server for Claude, Cursor, Codex and other MCP clients that searches X posts and reads public profiles and threads. Install with `npx -y @openanysi/x-social-research-mcp`; data calls are pay-per-call with an OpenAny API key.
- [Deleted Tweets Finder](https://deletedtweetsfinder.com/recover-deleted-tweets) - Browser-based archive lookup for public X (Twitter) posts that merges Wayback Machine CDX captures across `twitter.com`, `x.com`, and `mobile.twitter.com`, decodes Snowflake IDs to millisecond UTC timestamps, and checks live availability without an X login. Includes a free pre-scan, free unlocked sample report, and 1 free single-post URL recovery per day (open-source MIT companion: [x-snowflake-wayback-kit](https://github.com/liuyan-wjy/x-snowflake-wayback-kit)).
- [FanOwl](https://fanowl.dev) - API for public X (Twitter) profiles, a user's posts and single posts as JSON, plus video transcripts and a hosted MCP server; the same key also covers TikTok, Instagram, YouTube, LinkedIn, Facebook and Threads. 100 free credits on signup.
- [Moot Thread Splitter](https://moot.fyi/tools/thread-splitter) - Split a draft into an X thread, compare breaks on Bluesky and Threads, then copy individual posts or download the thread as text. Runs in the browser without a login.
- [LeadsOnX](https://leadsonx.com) - Finds people on X (Twitter) who ask for a freelancer or an agency (video editing, thumbnails, design, websites, writing, social media, ads), checks every 5 minutes, and sends new leads to Telegram or email. Drafts a reply that you send yourself. No X login. 10 free leads, then from $10/month. REST API and MCP server.
- [TimelineDeck](https://github.com/htanaka1234/TimelineDeck) - Open-source (MIT) desktop client that tiles X's official web timelines, with multiple accounts, decks and windows, and word, region and language filters per tile. Alpha for Windows, with macOS and Linux previews.
- [YouMind](https://youmind.com/x) - AI learning and creation workspace to research, script, and organize X (Twitter) posts and threads, and work for TikTok, Instagram, LinkedIn, YouTube and Threads.
- [XPilot](https://xpilot.one/en/) - Compare X posts by total views and average views per hour, build advanced searches, and check post length in your browser.
- [X (Twitter) Character Counter by Findly.tools](https://findly.tools/free-tools/twitter-character-counter) - Free browser counter that counts a post the way X does (each link 23, each emoji 2), checks the same text against Bluesky, Mastodon, Threads and LinkedIn limits, and splits a long post into a thread. No sign-up.
- [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/social?utm_source=awesome-twitter-tools&utm_medium=integration) - Search public posts and get profiles and replies as structured data via API, CLI or MCP. Use Firecrawl Scrape to read pages linked from posts.

<!-- Browser Extensions -->
## Browser Extensions

- [Twitter Video Assist](https://chrome.google.com/webstore/detail/twitter-video-assist/cledppeceojodgghbbkaciochldmpdfk?&hl=en) - For your better Twitter video experience.
- [Notifier for Twitter](https://chrome.google.com/webstore/detail/notifier-for-twitter/ikknnkomiokeodcdkknnhgjmncfiefmn?&hl=en) - Brings new tweet notifications to Chrome.
- [Twitter Web - Night Mode](https://chrome.google.com/webstore/detail/twitter-web-night-mode/cadmiljohldbooihfbkjkobepojailca?&hl=en) - Android/iOS like night mode for twitter web app.
- [Mass follow for Twitter](https://chrome.google.com/webstore/detail/mass-follow-for-twitter/lfmanfkmmgfigbnjibfemdnnfjboficn) - A feature-rich extension to mass follow and unfollow on Twitter.
- [Bellevue](https://chromewebstore.google.com/detail/bellevue-image-viewer-hov/pcanfkjoeklodjkejejioenncaihechb) - Open X images at their original size with zoom and pan, and see any thumbnail full-size by holding Alt.
- [Twitter Unfollow All](https://chrome.google.com/webstore/detail/twitter-unfollow-all/gnljhgbcmacopdfedmiaccgfijmnfppo) - Allows you to unfollow many users on Twitter with a simple click.
- [Bird Nest for Twitter](https://chrome.google.com/webstore/detail/bird-nest-for-twitter/cdoinklelehcpndgmcddkkdhibpoglnk) - The fastest way to tweet from Chrome.
- [Twitter Pixel Helper](https://chrome.google.com/webstore/detail/twitter-pixel-helper/jepminnlebllinfmkhfbkpckogoiefpd) - Displays an icon if there is a Twitter website tag on a given page.
- [QuickTweet](https://chrome.google.com/webstore/detail/quicktweet-for-multiple-t/kalepocfmlnefnjlbecpkidgdaigibml) - Single click Sign-in Assistant and Account Switcher for multiple Twitter™ accounts.
- [EmojiPanel for Twitter (Previously EmojiT)](https://chrome.google.com/webstore/detail/emojipanel-for-twitter-pr/jfjmncmbmpnaljmmcmeefmkmionkojmd) - Emoji dropdown panel for twitter.com.
- [Share on Twitter](https://chrome.google.com/webstore/detail/share-on-twitter/gkjgmeeoldebbdoehhngapnlfmdbmiie) - Easily share current tab, links and selected text on Twitter, using toolbar button, keyboard command and context menu options.
- [Twitter Block Chain](https://chrome.google.com/webstore/detail/twitter-block-chain/dkkfampndkdnjffkleokegfnibnnjfah) - Blocks all users on a following/followers page.
- [Easy for Twitter](https://chrome.google.com/webstore/detail/easy-for-twitter/lkbkfblojdaocdljndhaopfglpmboeki) - Twitter Lite for Chrome. Better then TweetDeck. Tweet to Web. Follow, Unfollow, Share, Download, Video, Like. Live Notifications.
- [Twitter Media Downloader](https://chrome.google.com/webstore/detail/twitter-media-downloader/cblpjenafgeohmnjknfhpdbdljfkndig) - Download images/videos of user's media-timeline on Twitter.
- [Remove Promotions for Twitter](https://chrome.google.com/webstore/detail/remove-promotions-for-twi/anbilhcdogbnkeohnkdmlkhegmahngod) - Remove promoted Trends, Accounts, & Tweets from the Twitter website.
- [Emojery](https://chromewebstore.google.com/detail/emojery/nlkebphkgappggophjobchogdmdiaajd) - Adds emoji reactions beside the Like button on X posts and on other supported sites, with public counts anyone can recount.
- [HashPlug - Add Twitter Search to Google](https://chrome.google.com/webstore/detail/hashplug-add-twitter-sear/hfbojcndmfkenfoiaengklhlociepkef) - A Twitter Extension for Chrome that adds Realtime Twitter search results into Google in an unobtrusive manner.
- [Twitter detector](https://chrome.google.com/webstore/detail/twitter-detector-detect-t/papcdbgfejihdinhieggiamjnkclhkck) - This extension adds a twitter icon into the url / address bar when it finds all twitter accounts for the page its on.
- [Twitter Volume Control](https://chrome.google.com/webstore/detail/twitter-volume-control/geeghoallaenmelpkedpgjpllljkfeap) - Adds a volume slider to twitter videos.
- [Twitter Video Downloader](https://chrome.google.com/webstore/detail/twitter%E7%94%A8%E3%81%AE%E3%83%93%E3%83%87%E3%82%AA%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%80%E3%83%BC/nmhepkajegobkleolkjfnleahifmilfj?hl=en) - Download your favorite videos or images on Twitter.
- [Xbase — Twitter Bookmark Manager](https://chromewebstore.google.com/detail/xbase-%E2%80%94-get-more-out-of-x/ipldmffgjegnflofelcomladejjllfli?hl=en) - Upgrade your Twitter with our powerful twitter bookmark manager, with instant search, tags and note-taking.
- [Twitter Mark](https://chromewebstore.google.com/detail/twitter-mark/phoiffgkjjfnjfljnjgmpobmanghlaga) - A local-first X/Twitter bookmark and likes archive with read-only sync, search, tags, and JSON backup.
- [Not for You](https://chromewebstore.google.com/detail/not-for-you/pakdneaipkfgaahgbafblmdebfoadjca) - Turns off the For You timeline, trends and suggested accounts, so X stops deciding what you see. Does the same on YouTube, Instagram, TikTok, Reddit, LinkedIn, Threads and Facebook. Open source.
- [X Viral Monitor](https://chromewebstore.google.com/detail/x-viral-monitor/dkplofpecmjmbhgjgleeflcnfgfkdfpd) - Shows views per hour on every tweet and ranks the fastest-rising posts on the page, so you can spot viral tweets early. Open source.
- [X Vision for X](https://chromewebstore.google.com/detail/x-vision-for-x/mgljfflddfmhpefojkldeeleijdfefpd) - Adds an opportunity score and reasons to posts on x.com, a queue of fresh reply opportunities, and tracks your replies back to X Vision. Read-only; never posts for you.
- [Smart Filter](https://smartfilter.net/twitter-x-filter) - Hides posts and replies on X that match your rules: keyword rules such as giveaway\*, or AI rules in plain English such as engagement bait. Hidden posts are one click away.
- [Yeet](https://chromewebstore.google.com/detail/knbfidiiikhjebpijhafdikkjhbgbefe) - Cross-posts between X and Threads in both directions, with text and up to 4 images. Runs locally in your browser with no API keys. Free and open source.
- [Muffle](https://usemuffle.com) - Turns off the X feed while posting, replies and DMs keep working, with an optional daily limit. Also hides people by the words in their bio, shows who unfollowed you and searches your bookmarks. Runs locally, no login. Freemium.
- [Creel](https://chromewebstore.google.com/detail/beildllmkhjnebibpaenchhkoalacgkk?utm_source=awesome-twitter-tools&utm_medium=directory&utm_campaign=listing) - Exports your X bookmarks with folders, likes, posts, followers and lists to CSV, Excel and JSON, locally in your browser. Free up to 1,000 records per export; paid plans are one-time.
- [Social Media Bot](https://www.pelock.com/products/social-media-bot) - Automate likes/unlikes, follows/unfollows, reposts/unreposts, bookmarking on X. Highly customizable, localized in 45 languages. Compatible with Chrome, Firefox, Edge.
- [STOP SLOP](https://chromewebstore.google.com/detail/stop-slop/nhcffcobenbolefgdokapilaneemenbg?utm_source=awesome-twitter-tools&utm_medium=directory&utm_campaign=listing) - Tags likely AI-written posts on X, LinkedIn and Reddit by certainty and lets you review, mark, collapse or hide them as you scroll. Local checks plus 5,000 free cloud checks a month; no signup.
- [saves](https://usesaves.com) - AI bookmark manager for X bookmarks, Instagram saved posts and TikTok favorites. The Chrome extension imports your saves, sorts them into folders with summaries and tags, and makes them searchable by your AI agent over MCP. 10 saves free, then $4/month.
- [Xhandy](https://chromewebstore.google.com/detail/xhandy/ddchjfknionekeplnehokjbngoeccaan) - Labels posts on X with views per hour, follow status and your history with the author, drafts replies with AI on your own API key, and keeps private notes on people. You press send; it never clicks or posts for you. Free and open source.
- [Twitter Follower](https://www.twitter-follower.com/en) - Unofficial Chrome extension that bulk follows (or unfollows) every account shown on a Twitter profile list page with one click. 10-day free trial.

<!-- Research Papers -->
## Research Papers

### Sentiment Analysis

- [A system for real-time twitter sentiment analysis of 2012 us presidential election cycle](https://aclanthology.info/pdf/P/P12/P12-3020.pdf)
- [Emoticon smoothed language models for twitter sentiment analysis.](http://www.aaai.org/ocs/index.php/AAAI/AAAI12/paper/viewFile/5083/5319)
- [Twitter Sentiment Classification using Distant Supervision](https://www-cs.stanford.edu/people/alecmgo/papers/TwitterDistantSupervision09.pdf)
- [Twitter as a Corpus for Sentiment Analysis and Opinion Mining](http://crowdsourcing-class.org/assignments/downloads/pak-paroubek.pdf)
- [Twitter sentiment analysis: The good the bad and the omg!](http://www.aaai.org/ocs/index.php/ICWSM/ICWSM11/paper/download/2857/3251?height%3D90%%26iframe%3Dtrue%26width%3D90%)
- [Like It or Not: A Survey of Twitter Sentiment Analysis Methods](https://dl.acm.org/citation.cfm?id=2938640)

### Anomaly, Fraud and Spam Detection

- [Fame for sale: efficient detection of fake Twitter followers](https://www.sciencedirect.com/science/article/pii/S0167923615001803)
- [Fraudar: Bounding graph fraud in the face of camouflage](https://dl.acm.org/citation.cfm?id=2939747)
- [Don't follow me: Spam detection in Twitter](http://www.hughchristensen.co.uk/papers/socialNetworking/SECRYPT2010_Wang.pdf)
- [Detecting Automation of Twitter Accounts: Are You a Human, Bot, or Cyborg?](http://www.ijirset.com/upload/2017/august/286_Implemnattaion_IEEE.pdf)

### Event Detection

- [Earthquake shakes Twitter users: real-time event detection by social sensors](https://dl.acm.org/citation.cfm?id=1772777)

### Stock Market Prediction

- [Twitter mood predicts the stock market.](https://arxiv.org/abs/1010.3003)
- [Using Twitter to Predict the Stock Market](https://link.springer.com/article/10.1007/s12599-015-0390-4)

### User Behaviour and Network Analysis

- [What is a Twitter, a Social Network or a News Media?](https://dl.acm.org/doi/10.1145/1772690)
- [Why we twitter: understanding microblogging usage and communities](https://dl.acm.org/citation.cfm?id=1348556)
- [Personalized Recommendation of Twitter Lists Using Content and Network Information](https://www.aaai.org/ocs/index.php/ICWSM/ICWSM14/paper/download/8120/8142)

<!-- Datasets -->
## Datasets

- [Trump Tweets, 5/4/09 - 12/5/16](https://data.world/lovesdata/trump-tweets-5-4-09-12-5-16) - All 30,385 Trump tweets as of 1/27/2017.
- [Elon Musk Tweets-Until 4/6/17](https://data.world/adamhelsinger/elon-musk-tweets-until-4-6-17) - Elon Musk's tweets from 2010-06-04 to 2017-04-05.
- [476 million Twitter tweets](https://snap.stanford.edu/data/twitter7.html) - 467 million Twitter posts from 20 million users covering a 7 month period from June 1 2009 to December 31 2009.
- [Twitter Sentiment Analysis](https://github.com/TharinduMunasinge/Twitter-Sentiment-Analysis) - Dataset for Twitter Sentiment Analysis.
- [The #BTW17 Twitter Dataset, Recorded Tweets of the Federal Election Campaigns of 2017 for the 19th German Bundestag](https://zenodo.org/record/835735#.WyqTj3WFO-o) - Dataset comprising of Twitter interactions related with German politicians of the most important political parties over several months in the prephase of the German election campaigns in 2017.
- [Sentiment140 dataset with 1.6 million tweets](https://www.kaggle.com/kazanova/sentiment140) - This is the sentiment140 dataset. It contains 1,600,000 tweets extracted using the twitter api. The tweets have been annotated (0 = negative, 2 = neutral, 4 = positive) and they can be used to detect sentiment.
- [Twitter Data set for Arabic Sentiment Analysis Data Set ](https://archive.ics.uci.edu/ml/datasets/Twitter+Data+set+for+Arabic+Sentiment+Analysis) - Twitter Data set for Arabic Sentiment Analysis Dataset.
- [Twitter event datasets (2012-2016)](https://figshare.com/articles/Twitter_event_datasets_2012-2016_/5100460) - This collection includes data for 30 different Twitter datasets associated with real world events. The datasets were collected between 2012 and 2016, always using the streaming API with a set of keywords.
- [Twitter Events Dataset](http://u.cs.biu.ac.il/~nlp/resources/downloads/twitter-events/) - A dataset for consolidated open knowledge representation of multiple redundant texts.
- [Twitter News Dataset](https://users.dcc.uchile.cl/~mquezada/breakingnews/) - This dataset consists on 5234 news events obtained from Twitter.
- [Measuring User Influence in Twitter: The Million Follower Fallacy (ICWSM 2010)](http://twitter.mpi-sws.org/data-icwsm2010.html) - Measuring User Influence in Twitter: The Million Follower Fallacy paper dataset accepted at Proceedings of the 4th International AAAI Conference on Weblogs and Social Media (ICWSM).
- [What is Twitter, a Social Network or a News Media? (WWW 2010)](http://an.kaist.ac.kr/traces/WWW2010.html) - Twitter dataset of 41.7 million user profiles, 1.47 billion social relations, 4,262 trending topics, and 106 million tweets.
- [A Long-Term Analysis of Polarization on Twitter (ICWSM 2017)](https://users.ics.aalto.fi/kiran/polarizationTwitter/) - A large longitudinal Twitter dataset of 679,000 users and look at signs of polarization in their (i) network - how people follow political and media accounts, (ii) tweeting behavior - whether they retweet content from both sides, and (iii) content - how partisan the hashtags they use are.
- [Real-Time Classification of Twitter Trends - Dataset](http://nlp.uned.es/~damiano/datasets/TT-classification.html) - Trend-classification dataset accompanying a paper in the Journal of the American Society for Information Science and Technology.
- [Twitter Event Detection dataset](https://easy.dans.knaw.nl/ui/datasets/id/easy-dataset:68149) - EVENT DETECTION IN TWITTER: A MACHINE-LEARNING APPROACH BASED ON TERM PIVOTING, Nijmegen, the Netherlands : Radboud University.
- [Resources for Research on Crisis Informatics (natural disasters and man-made disasters)](http://crisisnlp.qcri.org/) - 5 resources related to crisis information.
- [Hurricane Harvey Twitter Dataset](https://digital.library.unt.edu/ark:/67531/metadc993940/) - Twitter JSON data for Tweets related to Hurricane Harvey and the subsequent flooding along the Texas gulf region.
- [NFL Tweet Dataset](http://www.cs.cmu.edu/~ark/football/) - A dataset of NFL game data from the 2010-2012 NFL seasons along with IDs of tweets from the Twitter gardenhose that were automatically aligned to particular games/teams.
- [Datasets for Social Network Analysis](https://www.aminer.cn/data-sna) - Multiple Twitter datasets and other social network analysis datasets.

<!-- Famous Twitter Lists -->
## Twitter Lists

- [Machine Learning](https://twitter.com/alisohani/lists/machine-learning/members) - A public list by Ali Sohani.
- [Crypto/Blockchain/ICOs](https://twitter.com/Scobleizer/lists/crypto-blockchain-icos) - A list of people and companies in the cryptocurrency/blockchain and ICO spaces.
- [Women in Data Science](https://twitter.com/BecomingDataSci/lists/women-in-data-science) - Women doing data science, big data, machine learning, statistics, etc.
- [Deeper Learning](https://twitter.com/leefink/lists/deeper-learning) - A public list by Lee Finkelstein.
- [Soc Sci Academic Tweeters](https://twitter.com/LSEImpactBlog/lists/soc-sci-academic-tweeters) - Anthropology, economics, geography, law, political science and sociology.
- [NLP](https://twitter.com/discernerco/lists/nlp) - This is a list of accounts tweeting about natural language processing.
- [Startup Founders](https://twitter.com/kaz/lists/founders) - A list of web startup founders.
- [Fake Twitter Accounts](https://twitter.com/choicechuck/lists/fake-tweeps) - A public list by Chuck Klosterman.

<!--License-->
## Pairing with GetXAPI for Cheaper Read Operations (Optional)

For users who need a cheaper or higher-rate-limit option for read-only Twitter (X) operations such as tweet search, profile lookup, and follower lists, this project can be paired with [GetXAPI](https://getxapi.com), a budget Twitter / X data API priced at $0.05 per 1K tweets versus the official X API basic tier at $200 / month.

Two integration patterns:

**Pattern 1: run side-by-side in your AI client.** Keep this project for its primary workflow and add the official GetXAPI MCP server (linked in the quick start below) for read-heavy tasks. Each tool name routes to the backend best suited for that operation.

**Pattern 2: add a backend toggle.** For a code-level reference of an optional alternative backend behind a single env variable, see the [PR pattern merged into a sibling project](https://github.com/GenAIwithMS/twitter-mcp/pull/3).

GetXAPI quick start:

- [Signup](https://getxapi.com/signup) - $0.50 free credit, no card required.
- [Official GetXAPI MCP server](https://github.com/getxapi/getxapi-mcp) - Source and setup instructions.
- npm: `@getxapi/mcp`
- Pay-per-call pricing: $0.001 / call, $0.05 / 1K tweets.

This pairing is fully optional. No behavior change for existing users.

## License

[![CC0][license-badge]][license-url]

[license-badge]: http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg
[license-url]: https://creativecommons.org/publicdomain/zero/1.0/

