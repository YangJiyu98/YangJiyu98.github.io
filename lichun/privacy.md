---
layout: lichun
title: Lichun privacy policy
description: "How Lichun handles your information: no account, no ads, no tracking. Your birth details stay on your phone. Yun, the AI chat, sends your chart and question to our AI provider to write each reply."
permalink: /lichun/privacy
last_modified_at: 2027-01-02
---

# Lichun privacy policy

_Last updated: 2 January 2027_

Lichun is an almanac and chart app for Singapore and Malaysia. This policy explains what it does with your information. The short version: **Lichun has no account, no ads and no tracking. Your birth details stay on your phone. If you use Yun, the AI chat, your question and your chart go to our AI provider to write the reply.**

[简体中文](#简体中文)

## What stays on your phone

- **Your birth details,** if you enter them: the date (solar or lunar), the time if you give one, your birthplace as a city name with its time zone and longitude, and your sex or "Prefer not to say". Lichun works out your charts on the phone from these. Lichun never asks for your position. Only the longitude of the place you typed sets your chart's hours.
- **Your saved profile and settings:** your language, whether the daily 签 shows, and your reminder choices.
- **A few counters for the review prompt:** the date of first launch, how many times a task finished well, and the app version when Apple's rating box last asked.
- **Your path record,** which keeps the last 62 days you used it: which steps of the daily path you did and which lot you drew.
- **Set-aside copies:** if a saved file can't be read (damaged, or written by a newer version of Lichun), the app keeps up to 3 old copies per saved file instead of deleting them. You don't see them in the app.

All of this is in the app's own storage on your phone. If you back up your phone to iCloud or a computer, it is in that backup too, so your chart, settings and reminder choices come back when you restore to a new phone. We never receive any of it.

## Reminders

Lichun's reminders are local notifications that your phone schedules by itself. They are silent alerts: no sound, no badge. No server is involved. The phone asks for permission the first time you turn a reminder on. You can turn reminders off in the You tab or in iOS Settings.

## Purchases and ratings

- **Lichun Plus** (monthly, or yearly with a 7-day free trial), the all-years almanac and the Your 2027 reading (both one-time purchases) are bought through the App Store with your Apple Account. The App Store shows the price before you buy. Apple handles the payment and Lichun never sees your payment details.
- **Ratings.** Lichun may show Apple's own rating box now and then. What you choose goes to Apple, and Lichun never learns it.

## Helplines

The Helplines screen is built into the app, and its list is stored in the app, so it works offline and sends nothing when it opens. Tapping a number opens your phone's call or text screen. Tapping a website opens it in your browser, and that site can see your visit under its own policy. The screen doesn't ask who you are and doesn't record that you opened it. The [crisis page](crisis) says more.

## Yun, the AI chat

Yun is an AI. It is not a person and not a fortune-teller. It explains the almanac and your chart, and it doesn't predict what will happen. Before your first message you read a notice, "How Lichun uses AI", and agree to it. Among other things, it says that companion chatbots may not be suitable for some minors. Everyone, at every age, also sees a reminder as a banner above the text box, which you can dismiss (New York General Business Law §1702). At your first chat of each day, it says "Yun is an AI, not a person." After every 3 hours of use it says "Yun is an AI, not a person. Take a break if you like."

**Who can use it.** Yun is available in English only for now, and it is hidden when Lichun is set to Chinese. Yun is for people 13 and over, and asks no age question of its own. Your birth date in You › Birth details decides your age group, and Yun asks you to add one if there is none. Where the law requires it, as in some US states, Lichun also asks Apple for your age range, and the younger of the two counts. Under 13, Yun stays closed, nothing is sent, and the rest of Lichun works as before. From 13 to 17 you count as a minor, and from 18 as an adult. On the South Korean App Store, Yun is for people 14 and over. You can change your birth date at any time. Apple's answer and its date stay on your phone. A message carries only your age group: adult or minor.

**What goes to our server.** Each time you send a message, the app sends this to our server:

- your message, and your earlier turns in the chat (the newest that fit: up to 12 turns, 5,000 characters in all);
- your chart: the eight characters of your four pillars (the hour pillar only if your birth time is known), your Day Master and your luck pillars. The luck pillars are sent only if you gave your sex, and the direction they run in depends on it. If you chose "Prefer not to say", no luck pillars are sent;
- your region: your phone's region setting, as a country code, so Yun can pick the right helplines. It is a setting, not your location;
- today's date on your phone, your language, your age group, and the version of the notice you agreed to;
- if you have Plus, your App Store purchase proof, so the server can tell Plus from free;
- a random id made for this install, App Attest proof (see below) and a request id.

Your birth date, time, place and sex stay on your phone. They are never sent as fields of their own, and our server rejects a message that carries one, by name. Only the chart worked out from them is sent. That chart carries some of what they say: the pillars come from your birth date and, to the two-hour slot, your birth time, and the direction your luck pillars run depends on your sex. Nothing is sent until your age group is known and you agree to the notice, and every message is sent over an encrypted connection (https).

**What goes to our AI provider.** Our server passes on to our AI provider, to write the reply:

- your message and your earlier turns, cut to the newest 4,000 characters;
- chart facts, only as the answers Yun's tools give when it looks them up;
- if you are an adult, the Yun preferences saved for you (topics, length, tone and language);
- your age group, today's date and your locale.

Our safety checks use fixed rules and, when available, an AI check. The AI check and the reply check also send our AI provider your message, your earlier turns and the draft reply. Our AI provider gets only what this section names, to write and check the reply. We don't name the company in the app.

**What our server keeps.** Your chart is used for that one reply and isn't stored, logged or counted. The server keeps:

- for adults only, the preferences you ask Yun to remember, chosen from a fixed list: topics you care about, reply length, tone and language. Nothing you type freely is kept. Yun keeps no preferences for minors. Preferences are deleted 13 months after your last chat;
- plain counts of the messages your install sent, the model use they took and the safety checks run, tied to an anonymous install id, not to you. Each count is deleted a day after the day or month it counts has ended;
- if you have Plus, which installs used your purchase this month (at most five), tied to Apple's transaction id for your purchase (not your Apple ID). These are deleted a day after the month ends. If Apple tells us a purchase was refunded or revoked, its transaction id is kept so it can't be used again, and deleted 13 months later;
- the App Attest records, described next.

**App Attest.** The app proves to our server that it is a genuine Lichun, using Apple's App Attest, and the server turns that into an anonymous install id. It is how the server counts your free messages and keeps one phone from using more than its share. Nothing about App Attest leaves your phone until you first use Yun. The server keeps:

- the App Attest key record: the key's id and public key, a counter, whether it came from a test or App Store build, a one-way hash of the token the server gave your phone (not the token itself), and when the key was made and last used. It is deleted 13 months after its last use;
- a device link: a one-way hash of the random id your phone sends, and the install id it belongs to. It is deleted 13 months after it was made;
- the one-time challenges your phone signs, which are deleted when used or when they expire.

None of these hold messages. "Delete my Yun data" does not remove them, so deleting does not reset the free count.

**What stays only on your phone.** Your conversation (the thread), your agreement to the notice, Apple's age answer and the timing of the reminders are saved on this phone only, in a folder that is left out of iCloud and computer backups. New conversation clears the thread. Deleting the app removes these files. The random install id, the App Attest key's id and token, and your purchase proof are kept in the iOS Keychain on your phone, which can survive deleting the app.

**Your free messages.** Free use is 5 messages a month, and no more than 5 in a day. Plus is 30 a month, and no more than 20 in a day.

**Delete my Yun data.** In the You tab, "Delete my Yun data" asks you to confirm, then asks our server to erase your Yun data. The server deletes your profile (your saved preferences), drops your counts from earlier days and months, and frees your Plus seat, so your install comes off the purchase's list. Only after the server confirms does the phone clear its own Yun files: the thread, your agreement, Apple's age answer and the reminder timing. Your chart and birth details are not touched. If the server can't be reached, nothing is deleted and the app says "Couldn't delete your Yun data", so you can try again. What stays on the server: today's and this month's counts until they end, so erasing doesn't reset your allowance, and the App Attest records above. If you have chatted as an adult and your age group then drops (to minor, or under 13), the app sends the same erase to the server by itself.

## What Lichun does not do

- No account, no email address, no phone number and no name needed.
- No advertising, no tracking across other apps or sites, no data brokers, and no sale or sharing of your data.
- No analytics, no crash-report service, and no third-party code that collects data.
- No location services, contacts, photos, camera or microphone.
- Outside Yun, no AI service receives anything you enter. Some of the app's text was written with AI before release, checked, and bundled in the app. That includes the readings, and each one is marked "Written with AI": Your day, the daily lot's plain words and question, your chart's overview, each animal's 2027 outlook, and the Your 2027 reading.

## Deleting your data

Deleting the app removes your birth details, settings and Yun thread from that phone. The install id, App Attest key and purchase proof are kept in the iOS Keychain, which can survive deleting the app, so a reinstall may find them. An older iCloud or computer backup keeps your birth details until that backup is replaced or deleted. For what our server holds, use "Delete my Yun data".

## Children

Lichun is rated 13+ and isn't directed at children under 13. Yun is closed to anyone under 13.

## Your rights

You can see and change your details in the app. We hold nothing about you except what Yun's section above lists, and "Delete my Yun data" removes most of that, but not the App Attest records. To ask what we hold, to ask for a correction, or to ask us to delete something, write to the address below.

## Changes

If this policy changes, the new version will be posted here with a new date at the top. If a later version collects or sends something new, we will update this page and the App Store privacy details before it is released.

## Contact

Questions about this policy: lukacvetko58@gmail.com

Lichun is published on the App Store by the developer named on its App Store page.

---

<div lang="zh-Hans" markdown="1">

## 简体中文 {#简体中文}

# 立春隐私政策

_最后更新：2027年1月2日_

立春是面向新加坡和马来西亚的黄历和八字 App。本政策说明立春如何处理你的信息。简要地说：**立春没有账号、没有广告、没有追踪。你的出生信息只留在你的手机上。如果你使用运（AI 聊天），你的问题和命盘会发送给我们的 AI 服务提供方来写回复。**

### 留在你手机上的内容

- **你的出生信息**（如果你输入）：日期（公历或农历）、你提供的出生时间、以城市名称加时区和经度表示的出生地，以及性别或"不愿透露"。立春在手机上用这些信息算出你的命盘。立春不定位：从不询问你的位置，只用你输入的出生地的经度来确定命盘的时辰。
- **你保存的档案和设置：**语言、每日签是否显示，以及提醒选项。
- **评分提示用的几个计数：**首次启动的日期、做完一件事的次数，以及上次询问评分时的 App 版本。
- **你的每日路径记录：**保留你最近使用过的 62 天：你做了路径的哪几步、抽到了哪支签。
- **留存的旧副本：**如果保存的文件读不出来（损坏，或由更新版本的立春写入），App 不会删除，而是每个保存的文件最多留 3 份旧副本。App 里看不到它们。

这些都保存在手机上 App 自己的存储空间里。如果你用 iCloud 或电脑备份手机，它们也在备份里，所以换新手机恢复时，命盘、设置和提醒选项会回来。我们从不接收这些信息。

### 提醒

立春的提醒是手机自己安排的本地通知，静音，没有声音和角标，不经过任何服务器。你第一次打开提醒时，手机会请求权限。你可以在"我"页或 iOS 设置里关闭。

### 购买和评分

- **立春 Plus**（按月，或按年并含 1 周免费试用）、全年份黄历和"你的 2027 年解读"（后两者都是一次性购买）通过 App Store 用你的 Apple 账号购买。App Store 会在你购买前显示价格。付款由 Apple 处理，立春看不到你的付款信息。
- **评分：**立春有时会显示 Apple 自己的评分框。你的选择交给 Apple，立春不会知道。

### 求助热线

"求助热线"内置在 App 里，热线名单也存在 App 里，所以没有网络也能用，打开时不会发送任何东西。点按号码，会打开手机的通话或短信界面。点按网站，会在浏览器里打开，该网站按它自己的政策可以看到你的访问。"求助热线"不问你是谁，也不记录你打开过它。更多内容见[危机处理页面](crisis)。

### 运（AI 聊天）

运是 AI，不是真人，也不是算命先生。它讲解黄历和你的八字，不预测将来。发第一条消息之前，你会先读到"立春如何使用 AI"这份告知，并表示同意。告知里还提到，陪伴型聊天机器人可能不适合部分未成年人。无论年龄大小，每位用户还会在输入框上方看到一条可以关闭的提醒横幅（纽约州《一般商业法》第 1702 条）。每天第一次聊天时，横幅写着："运是 AI，不是真人。"每使用 3 小时后，横幅写着："运是 AI，不是真人。不妨休息一下。"由于运目前只用英文回答，1.0 版中这些提示会以英文显示。

**谁可以使用。**运目前只提供英文版，立春设为中文时运不会显示。运面向 13 岁及以上的用户，不会自己问你的年龄。你的年龄分组以"我 › 出生资料"里的出生日期为准，没有填写时运会请你补上。在法律有要求的地方（例如美国部分州），立春还会向 Apple 询问你的年龄范围，以两者中较小的年龄为准。未满 13 岁，运不会开放，也不会发送任何内容，立春的其他功能照常使用。13 至 17 岁算作未成年人，18 岁起算作成年人。在韩国区 App Store，运面向 14 岁及以上的用户。你可以随时修改出生日期。Apple 的回答和回答的日期只留在手机上。每条消息只带你的年龄分组：成年或未成年。

**发到我们服务器的内容。**你每发一条消息，App 会把下面这些发给我们的服务器：

- 你的消息，以及聊天里更早的几轮（取能容纳的最新几轮：最多 12 轮、共 5,000 个字）；
- 你的命盘：四柱八个字（只有知道出生时间时才有时柱）、日主和大运。只有你填写了性别才会发送大运，大运的顺逆取决于性别。如果你选了"不愿透露"，不会发送大运；
- 你的地区：手机的地区设置，以国家代码表示，让运选出合适的求助热线。它是一项设置，不是你的位置；
- 手机上的今天日期、你的语言、年龄分组，以及你同意的告知版本；
- 如果你有 Plus，你的 App Store 购买凭证，服务器据此区分 Plus 和免费；
- 为这次安装生成的随机 ID、App Attest 证明（见下文）和一个请求 ID。

你的出生日期、时间、地点和性别只留在手机上。它们不会作为单独的字段发送，我们的服务器会按字段名拒绝带有这些字段的消息。发送的只是由它们算出的命盘。命盘带有它们的一部分信息：四柱来自你的出生日期和精确到两小时时段的出生时间，大运的顺逆取决于你的性别。在确定你的年龄分组、你同意告知之前，不会发送任何内容；每条消息都通过加密连接（https）发送。

**交给我们 AI 服务提供方的内容。**我们的服务器把下面这些交给 AI 服务提供方来写回复：

- 你的消息和更早的几轮，截取最新的 4,000 个字；
- 命盘信息，只在运的工具查询时作为查询结果交给它；
- 如果你是成年人，为你保存的运的偏好（话题、回复长短、语气和语言）；
- 你的年龄分组、今天日期和语言地区设置。

我们的安全检查使用固定规则，并在可用时加上 AI 检查。AI 检查和回复检查也会把你的消息、更早的几轮和回复草稿发给 AI 服务提供方。AI 服务提供方只收到本节列出的内容，用来写回复和检查回复。我们在 App 里不写出这家公司的名称。

**我们的服务器保存什么。**你的命盘只用于这一条回复，不会被存储、记录或统计。服务器保存：

- 只限成年人：你让运记住的偏好，从固定选项里选：关心的话题、回复的长短、语气和语言。你随意输入的内容不会被保存。运不为未成年人保存偏好。偏好在你最后一次聊天 13 个月后删除；
- 你的安装所发消息的数量、模型用量和所做的安全检查的次数，对应匿名的安装 ID，而不是你本人。每项计数在它所计的那一天或那个月结束一天后删除；
- 如果你有 Plus，本月有哪些安装用了你的购买（最多五个），对应 Apple 为你的购买生成的交易 ID（不是你的 Apple ID）。这些在该月结束一天后删除。如果 Apple 通知我们某笔购买已退款或被撤销，会保留它的交易 ID，防止再次使用，13 个月后删除；
- App Attest 记录，见下文。

**App Attest。**App 用 Apple 的 App Attest 向服务器证明自己是真正的立春，服务器据此得到匿名的安装 ID。服务器用它来计算你的免费消息次数，防止一部手机用掉超出份额。在你第一次使用运之前，App Attest 不会有任何内容离开手机。服务器保存：

- App Attest 密钥记录：密钥的 ID 和公钥、一个计数器、它来自测试版还是 App Store 版、服务器发给你手机的令牌的单向哈希（不是令牌本身），以及密钥建立和最后使用的时间。在最后一次使用 13 个月后删除；
- 设备关联：你手机发送的随机 ID 的单向哈希，以及它所属的安装 ID。在建立 13 个月后删除；
- 你的手机签名用的一次性验证码，用过或过期后即删除。

这些记录里没有任何消息。"删除我的运数据"不会清除它们，所以删除不会重置免费次数。

**只留在手机上的内容。**你的对话、你对告知的同意、Apple 的年龄回答，以及提醒横幅的计时，只保存在这部手机上，放在不进入 iCloud 和电脑备份的文件夹里。"新对话"会清除对话。删除 App 会清除这些文件。随机安装 ID、App Attest 密钥的 ID 和令牌，以及购买凭证放在手机的 iOS 钥匙串里，删除 App 后它们可能仍然保留。

**免费消息。**免费用户每月 5 条，每天最多 5 条。Plus 每月 30 条，每天最多 20 条。

**删除我的运数据。**在"我"页里，"删除我的运数据"会先请你确认，再请服务器清除你的运数据。服务器会删除你的档案（你保存的偏好），去掉你之前各天和各月的计数，并释放你的 Plus 席位，把你的安装从购买的名单里移除。只有服务器确认之后，手机才会清除自己的运文件：对话、你的同意、Apple 的年龄回答和提醒横幅的计时。你的命盘和出生信息不受影响。如果连不上服务器，什么都不会删除，App 会显示"无法删除你的运数据"，你可以再试。服务器上会保留：今天和本月的计数，直到它们结束，所以删除不会重置你的次数；以及上面所说的 App Attest 记录。如果你曾以成年人身份聊天，之后年龄分组降低（变为未成年，或未满 13 岁），App 会自动向服务器发送同样的删除请求。

### 立春不做的事

- 不需要账号、电子邮箱、电话号码或姓名。
- 没有广告，不跨 App 或网站追踪，不与数据经纪人往来，不出售也不分享你的数据。
- 没有统计分析、没有崩溃报告服务，没有收集数据的第三方代码。
- 不使用定位服务，不读取通讯录和照片，不用相机或麦克风。
- 除运之外，你输入的内容不会发给任何 AI 服务。App 里有些文字在发布前用 AI 写成，经过检查后随 App 打包。其中包括各项解读，每一项都标有"由 AI 撰写"：今日与你、每日一签的白话解释和留给你的问题、命盘概览、每个生肖的 2027 年展望，以及你的 2027 年解读。

### 删除你的数据

删除 App 会把出生信息、设置和运的对话从这部手机上清除。安装 ID、App Attest 密钥和购买凭证放在 iOS 钥匙串里，删除 App 后可能仍然保留，重新安装时可能会找到它们。较早的 iCloud 或电脑备份会保留你的出生信息，直到该备份被替换或删除。服务器上的内容，请用"删除我的运数据"。

### 儿童

立春分级为 13+，不面向 13 岁以下儿童。运不向 13 岁以下的人开放。

### 你的权利

你可以在 App 里查看和修改你的信息。除了运的部分所列的内容，我们不持有关于你的信息，而"删除我的运数据"可以清除其中大部分，但不包括 App Attest 记录。如果你想了解我们持有什么、要求更正或要求删除，请写信到下面的地址。

### 变更

本政策如有变更，新版本会连同新日期发布在这里。如果以后的版本要收集或发送新的内容，我们会在该版本发布前更新本页和 App Store 的隐私详情。

### 联系

关于本政策的问题：lukacvetko58@gmail.com

立春由其 App Store 页面上列出的开发者发布。

</div>
