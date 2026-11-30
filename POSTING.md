# POSTING.md — how to post this video on X

**Deadline: today, 2026-12-01 14:00 CST (06:00 UTC). Post before then, or the entry is refused.**

## Steps

1. Open X in your browser, on your **public** account (posts must not be protected — anyone signed out must be able to see the post). Keep the account public until the results are out (due 2026-12-15).
2. Create a new post and **attach `video.mp4` from this repository** as a native video upload (not a link, not a GIF). X plays it in the post itself.
3. Paste the exact post text below (all three lines — it is 220 characters as X counts it, under the 280 limit).
4. Post it.
5. Copy the post link: Share → Copy link. It looks like `https://x.com/<your handle>/status/<id>`.
6. Send that link back to Muse. Muse will put it in `POST.json`, commit and push, then bundle, check and submit the entry to make.fun before the deadline.

## Exact post text (copy as-is)

```
Nine seconds before the deadline: entries landing, the board settling, the lock. $100 on the line, top 50 share it.
Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600
makefun-macaroni-board-tofu
```

What each line does:

- Line 1 says what the video shows.
- Line 2 is the bounty's required line: it carries both `@makefunai` and the make.fun bounty link.
- Line 3 is this account's make.fun play code for this bounty — the house reads it from the post text.

## Do not

- Do not post after 14:00 CST today — a post after the deadline is no post of this contest.
- Do not delete the post or protect the account before the results are out.
- Do not buy views, likes, reposts or replies — bought engagement disqualifies the entry.

## Status

`POST.json` in this repository currently holds `{"url": ""}` as a placeholder. It will be filled with the real post URL after you post, before submission.
