# Written by Joy — setup

## Live website
The site is published from the `main` branch of the public `Written-by-Joy` repository:
https://sebuanojoy.github.io/Written-by-Joy/

## Make your GitHub key (so only you can post)
1. GitHub → your photo → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `blog`. Expiration: pick a date (you can renew later).
3. Repository access: **Only select repositories → Written-by-Joy**.
4. Permissions → Repository permissions → **Contents: Read and write**. Nothing else.
5. Generate and copy the key (starts with `github_pat_`). Treat it like a password.

## Write
1. Open your blog with **#write** at the end of the address: `https://sebuanojoy.github.io/Written-by-Joy/#write`. Visitors never see a write button. (On your phone you can also tap the little ♡ in the footer 3 times.)
2. Enter your username (`sebuanojoy`), repository (`Written-by-Joy`) and the key. Tick "Remember me" only on your own device.
3. Tap **New entry**, write, then **Publish**. Visitors see it in about a minute.

## Good to know
- Visitors never see the Write tools. Without your key, nobody can save anything.
- The key stays in your browser. It isn't in the website's code.
- **Save as draft** hides an entry from visitors. **Lock** signs you out of Write mode.
- Pictures you add are saved to an `images` folder in your repo.
- If you named the repo something else, the login box remembers whatever you type.
- Lost or leaked key? Delete it on GitHub and make a new one.

## Daily posting (no HTML editing, ever)
- Your posts live in `posts.json`. The blog's design file (`index.html`) never changes when you post.
- Every time you tap **Publish**, the blog updates `posts.json` on GitHub for you. Visitors see the new entry in about a minute.
- Post from your phone or laptop. Just open your blog, tap **write** at the bottom, and unlock.

## Blog settings (the gear in the Write bar)
Change your blog name, the line under it, the top strip, the sticky note, your photo, the "about me" text, your portfolio link, the **Currently** list (reading, listening, etc.), your **playlist** name and link, and the **remember** note.
Empty boxes stay hidden from visitors, so the Currently and Playlist cards only appear once you fill them in.

## The café menu
Every visitor picks a drink from the café menu before the blog opens. Their cup then sits in the corner and slowly empties as they read. They can tap it to get a refill or change their drink. The menu shows once per visit, so it comes back the next time they open your blog in a new tab or browser session.

## Little extras for visitors
- **About page:** a polaroid of you that waves when tapped, flip cards with your favorites, award stickers to tap, your story so far, and kind words from your professors.
- **Fact jar** (sidebar): visitors shake it for a random fun fact. Edit the facts in **Blog settings → Fact jar**, one per line.
- **Leave a little heart:** each post has a heart button. Hearts are only remembered in the visitor's own browser, so there's no public count.
- **Barista greeting:** the café menu shows your photo saying hi.

## Your private edit button
- Tick **Remember me** when you unlock. After that, the blog opens in write mode on that device, with **New entry**, **Blog settings** and **Lock** at the bottom. Only you see them.
- On a shared computer, don't tick Remember me, and tap **Lock** when you're done.

## Guestbook
- Visitors write you a letter, pick a stamp and tap **seal & send**. It arrives in your Gmail through the same Web3Forms key your Her portfolio uses.
- If sending ever fails, visitors get a button that opens their own email app with the message already filled in.
- You can change your email or form key in **Blog settings → Guestbook**.

## Portfolio links
Your VA and media portfolios are linked in the sidebar, the about page and the footer. Change them in **Blog settings → My portfolios**.
