# Go-to-market for a solo-built app

What got a niche iOS app from zero to its first organic reach, written so the next app starts here. Product work is in `SKILL.md` and `PLAYBOOK.md`; this file is what happens around the release.

## 1. Accounts before content

- **One handle everywhere**, claimed the day the name is settled: Instagram, TikTok, X, YouTube, plus the domain. Sign them all up on one product email (a forwarder on the domain), never a personal one.
- **Instagram goes professional on day one** (Creator or Business). A personal account has no Insights, no scheduling and no Graph API. The switch asks to connect to Facebook: skip it and connect through the product's own Meta business portfolio instead, so a post can never go out from another brand's page. A Facebook user can own only a limited number of portfolios (9 here), so retire empty ones before you need a new one.
- **YouTube needs a brand channel**, and Google may hold it behind a selfie identity check. Start it early.
- **Campaign links per channel** (`yourdomain.com/ig`, `/tt`, `/yt`, `/x`) that redirect to the App Store URL with `ct=<source>` and your provider token. App Store Connect's App Analytics then splits downloads by channel with no SDK.
- **Juggling several brands in one browser is the main risk.** Before every post, read the handle on the composer or studio sidebar. A wrong-account post is public at once and hard to undo.

## 2. Content that travels

- **Short vertical reels, one lesson each.** The format that broke out (1.4k views on a channel with 11 followers): a result in the first frame, one sourced claim, dense measured data drawn on the real footage, no score, no sales beat. The format that flopped was a feature tour.
- **Use the product as the camera.** Run well-known athletes' public footage through the app's own analysis and post the overlay. It shows the product working on something people already care about. Credit the channel in the caption and the first comment, and tag the athlete: tagging is also what gets them to reshare. Check footage rights for each source first; your own site sticks to footage you own.
- **Every claim needs a source.** A niche audience corrects you in the comments, and one wrong number costs more than ten right ones earn.
- **Open on the hook frame and never on a static title.** The line is on screen from frame one.
- **Brand mark on every video and cover.** One small app icon in the same corner every time.
- **Make the product share like the reels.** When a user shares from the app, the video should end on the same kind of card the reels use (their numbers and how they were measured). Each user share then works as an ad.

## 3. Preview cards, per platform

The card someone scrolls past is the hook frame, never the end card.

| Platform | How to set it |
|---|---|
| Instagram | Upload a custom cover image in the composer |
| TikTok | Upload the cover in the TikTok Studio cover step |
| X | It is the video's first frame, so the render must open on the hook |
| YouTube Shorts | Studio > Thumbnail > **Select from video**, then the first frame. The "Upload file" thumbnail input accepts the file and silently ignores it for Shorts |

YouTube's frame picker offers about three frames (start, middle, end). A reel that ends on a long static end card fills two of the three with it, so the opening frame must be the hook.

## 4. Posting and scheduling without a third-party tool

Each platform's own scheduler covers this. Batch a week: render about 7 reels, the owner approves them in one sitting, and the agent schedules them all in one session.

| Platform | Native scheduling |
|---|---|
| YouTube | Studio > Visibility > Schedule |
| X | Composer > Schedule post |
| TikTok | TikTok Studio upload > When to post > Schedule (about 10 days ahead) |
| Instagram | Phone app only (Advanced settings > Schedule), or Meta Business Suite on the web once the account is professional and in a portfolio. The instagram.com web composer cannot schedule |

- X may put a new account's first posts behind a human-verification check (bot detection). The owner clicks it; an agent never solves it. Scheduled posts avoid most of these checks.
- Log every post (date, platform, id or URL, notes) in one CSV. That log is how you find the format that works.
- Same time every day beats finding the perfect hour.
- Official posting APIs (YouTube Data, Instagram Graph, TikTok Content Posting, X) let a server post unattended. TikTok must audit the app before it can post publicly, and X's API is paid, so start this once the format is settled.

### Instagram posting API: the setup order that works

Learned setting up one product's account (Dec 2026). Each step blocks the next, so do them in this order. The owner does every sign-in, accepts every term and clicks every Create; the agent drives the pages between.

1. **One business portfolio per product**, with the Instagram account added to it. The login screen's account picker lists only assets of the portfolio the app belongs to; an account outside it never appears. Never reuse another product's or a client's portfolio.
2. **Meta developer app**, use cases Instagram API and Pages, attached to that portfolio, contact email the product's own address. It can stay in development mode: an unpublished app can read and publish for accounts that hold a role on it, so no App Review is needed to post to your own account.
3. **Add the Instagram account as an Instagram Tester** (App roles), then accept the invite from that account (instagram.com > Settings > Apps and websites > Tester invites). Until it is accepted the token step fails.
4. **Generate the token** from the app dashboard. The first token is short-lived. Exchange it for a long-lived one (about 60 days) with the app secret, and refresh it on a timer before it expires.
5. **Check it read-only first:** `GET /me?fields=username,media_count`. The username in the reply must be the product's handle before anything is ever posted with that token.

- `debug_token` needs an app token (app id and secret) or a token of one of the app's developers, so token expiry cannot be read with the Instagram token alone.
- Field names differ between the Instagram login and Facebook login flavours of the API; an unknown field fails the whole call with error #100. Ask for few fields first.
- A Reel is published from a public `video_url`: create the container, poll until it is `FINISHED`, then publish. The file must be reachable by Meta's servers, so host it first.
- Secrets never go through chat. The owner copies the token or app secret and the agent reads it from the clipboard straight into the secret store (macOS: `pbpaste` into `security add-generic-password`), reads it back, then clears the clipboard. A value pasted into chat stays in the transcript: rotate it.
- No Facebook Page is needed for the Instagram login flavour. Old Pages can stay; deleting them gains nothing.
- TikTok and YouTube each need their own developer app and their own audit before public posts, so until those pass, schedule those two natively (table above) and automate Instagram only.

## 5. Store listing and release copy

- **What's New is written for the user, not as a changelog**: one line per thing they can now do, in their words, localised for every store language. Ship it with the version PR so it is never written in a rush at submit time.
- **One version in review at a time.** While a version waits for review its screenshots are locked, so plan listing changes for the next version.
- **Retention features double as marketing.** A note-to-self reminder, a weeks-in-a-row streak and a shareable report card bring users back and put the product in front of their friends.
- **Ask for a rating after a success moment** (a completed task), never on launch.

## 6. Launch-day checklist

- Release set to "after approval" only when the socials, site and campaign links are live. Otherwise release manually.
- Product Hunt: schedule ahead, first comment from the maker telling the build story, reply to every comment in the first hours.
- Post the launch reel on every platform within the same hour, each through its correct account.
- Watch App Analytics by campaign link for the first week, then double down on the channel that converts, not the one with the most views.
