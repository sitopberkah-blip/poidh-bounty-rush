# 📸 POIDH Bounty Rush

A free, mobile-friendly arcade game about bounty hunting on
[poidh](https://poidh.xyz): claims rain down from the sky and you — camera
basket in hand — catch the real photographic proof, collect the ETH prize and
contributor votes, and dodge the fake claims trying to sneak past the voters.

**Play it free (no sign-up):** https://sitopberkah-blip.github.io/poidh-bounty-rush/

Built for the POIDH bounty
**[🏆 "Make the best poidh mobile game" — poidh.xyz/base/bounty/1584](https://poidh.xyz/base/bounty/1584)**

## How it plays

- 👆 **Drag** (touch or mouse) to move your bounty hunter, or use ← → / A D.
- 📸 **Photo proof** +100 · Ξ **ETH** +50 · 🗳️ **Contributor vote** +30 and +2s ·
  👑 **Golden bounty** +300 (rare).
- 🚩 **Fake claims** and 🤖 **AI-generated fakes** cost you a life — 3 strikes
  and the voters reject you.
- 60 seconds on the clock, items fall faster as the deadline approaches, and
  chaining catches builds a combo multiplier up to ×5.
- Final screen gives your score, a rank (Rookie Hunter → Bounty Legend),
  stats, and one-tap share text. Best score is kept on your device.

## Why this theme

poidh is built on photographic proof: someone posts a bounty, hunters submit
photo claims, and contributors vote on the winner. Bounty Rush turns that
exact loop into a 60-second arcade game — proof is king, votes buy you time,
and fake/AI claims are the enemy every voter fears.

## Tech

- Single static page (`index.html`, no build step, no dependencies, no
  tracking, no third-party assets — emoji + canvas only).
- Canvas rendering with devicePixelRatio scaling, touch + mouse + keyboard
  controls, WebAudio blips, and vibration feedback on mobile.
- Open Graph image (`og.png`, 1200×630) references the POIDH bounty.

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE). Per the bounty terms, poidh is free to use,
modify, host, and redistribute this game.
