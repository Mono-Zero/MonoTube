# MonoTube

A web YouTube client. No app, no extension, no account, no server in the middle. Just a bookmark.

Get it: [mono-tube.vercel.app](https://mono-tube.vercel.app/)

## Why this exists

[NewPipe](https://newpipe.net/) proved you can have YouTube without the bloat, the tracking and the Google account. It's been the inspiration for MonoTube since the very first attempt, and it still is. But NewPipe lives on Android, and the web never had a real equivalent.

Every web alternative so far has run into the same wall: they fetch YouTube through a server. One server serving everyone looks exactly like a bot, so YouTube blocks it, and the instance dies. The only fixes are paid residential proxies or making users install an extension.

MonoTube takes a different route.

## How it works

Browsers block websites from talking to YouTube's API from another site (CORS). But that rule only applies between sites. Code running on youtube.com itself is same-origin, so YouTube's own API is open to it.

So MonoTube is a bookmarklet that loads on youtube.com/robots.txt, a tiny plain-text page with none of YouTube's usual megabytes of scripts. Once loaded, MonoTube replaces that page entirely and runs from there.

That means:

- Every request comes from your own browser, on your own connection. No shared server IP for YouTube to block, and nobody else's traffic mixed with yours.
- It's a real browser, so YouTube's BotGuard check passes the normal way and MonoTube gets proper WebPO tokens, the same as youtube.com.
- HD works. YouTube's newer SABR streaming is handled natively, so quality isn't capped at 360p like many alternatives.

Built on the shoulders of:

- [YouTube.js](https://github.com/LuanRT/YouTube.js) for talking to YouTube's internal API
- [googlevideo](https://github.com/LuanRT/googlevideo) for SABR streaming
- [Shaka Player](https://github.com/shaka-project/shaka-player) as the playback engine
- [BgUtils](https://github.com/LuanRT/BgUtils) for BotGuard and WebPO tokens

## What it offers

- Search, video pages with descriptions, and channel pages
- HD playback with a quality picker and a max-quality setting
- Original audio by default, with a picker for videos that carry auto-dubbed tracks
- Subscriptions without a Google account
- A home feed built from your subscriptions
- An optional algorithm (on by default) that only learns how long you watch each channel, never which videos. You can see exactly what it saved and clear it in settings.
- Watch history, off by default
- No autoplay, no Shorts
- Export and import your data, or wipe it all
- Light and dark themes
- A Bug patches list in settings showing what was fixed and when, with the current version in the corner

Everything MonoTube remembers stays in your browser. There's no MonoTube server collecting anything, because there's no MonoTube server.

## Limitations

Being honest about these:

- Two clicks to open. Click the bookmark once to jump to youtube.com/robots.txt, click it again to load MonoTube. Bookmarks can't keep running after they move you to a new page.
- It doesn't work on browser pages like a new tab or settings. Browsers block bookmarklets there on purpose. Setting your homepage to youtube.com/robots.txt makes it one click.
- Desktop first. Bookmarklets are clunky on phones. On Android, use NewPipe, it's the better tool there.
- Age-restricted videos won't play. YouTube only serves those to signed-in accounts.
- YouTube can still ask "are you a bot?" if a connection makes a lot of requests quickly. MonoTube backs off on its own when this happens, instead of making it worse.
- If you're signed into YouTube in the same browser, YouTube may still see your account cookies, since MonoTube runs on youtube.com. For full separation, use a browser or profile that isn't signed in.
- No comments, no live chat, no posting. MonoTube is for watching.
- YouTube changes things. When it does, MonoTube may break until it's updated. Fixes are listed under Bug patches in settings.

## Source and license

MonoTube's source repository is private, and this repo is its public face. The code the site serves is readable in your browser and is licensed under the MonoTube License, a short MIT-style license with two extra conditions: keep a visible "Powered by MonoTube" if you publish it, and no use for AI training. Full text: [LICENSE.txt](https://github.com/Mono-Zero/MonoTube/blob/main/LICENSE.txt)

The open-source libraries listed above, and everything they depend on, are used under their own licenses. Full notices: [mono-tube.vercel.app/THIRD_PARTY_NOTICES.txt](https://mono-tube.vercel.app/THIRD_PARTY_NOTICES.txt)

MonoTube is not affiliated with, endorsed by, or connected to YouTube or Google.
