# Realitygram

A mobile-first web app that looks and scrolls like Instagram, but is a mock: the accounts and the posts are data I keep for you, not a real network.

**Live:** https://realitygram.netlify.app

## What is in it

- Mock login screen. Any username and password get in. Nothing is sent anywhere.
- Feed with a stories row, post cards and endless scroll (it loops the posts so the feed never runs out).
- Posts can be text, image or video. Videos autoplay muted in the feed, and loop.
- Double-tap a photo to like it. Likes, saves and comments you add are kept in your browser only.
- Every account has a profile page: stats, bio, highlights and a 3-column grid.
- Bottom tab bar: home, search, reels, profile. Reels is a full-screen video scroll.
- Light and dark: it follows the phone's setting.

## Adding a post

Everything the app shows lives in one file: `data/data.js`.

Copy a block in `posts` and change it:

```js
{
  id: "p13",                                  // unique, never reuse
  account: "nightowl",                        // a key from accounts
  time: "2026-12-19T08:30:00+05:30",          // ISO date-time with offset
  type: "image",                              // "image" | "video" | "text"
  src: "assets/media/ph-4.jpg",               // image or video path
  poster: "assets/media/vid-1.jpg",           // video only: still frame
  text: "words on the card",                  // text posts only
  caption: "the line under the post",
  location: "Bangalore, India",               // optional
  likes: 1284,
  placeholder: true,                          // shows the PLACEHOLDER tag
  comments: [
    { account: "studio.zero", text: "nice", time: "2026-12-19T09:00:00+05:30" }
  ]
}
```

New media goes in `assets/media/`. Accounts and stories are in the same file.

`placeholder: true` puts a small PLACEHOLDER tag on the card so a seeded post is never mistaken for a real one. Remove the flag on posts that are yours.

## Files

```
index.html          app shell + icon sprite
css/app.css         all styling
js/app.js           feed, profiles, reels, stories, comments
data/data.js        accounts, stories, posts  <- the only file that changes day to day
assets/media/       photos, videos, avatars
assets/fonts/       wordmark font
```

No build step. It is plain HTML, CSS and JS, so any static host serves it as is.

## Credits

Icon paths, story-ring and feed structure adapted from
[leocosta1/instagram-clone](https://github.com/leocosta1/instagram-clone) (MIT, (c) 2020 Leonardo Costa).
Placeholder photos from Lorem Picsum. Video placeholders from public sample sets. Wordmark set in Grand Hotel (open licence).
