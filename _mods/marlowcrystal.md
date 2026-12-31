---
id: marlowcrystal
name: "Marlow's Crystal Optimizer"
type: smod
summary: >
  Optimization that fixes waiting on the server after crystal break.
description: >
  Marlow's Crystal Optimizer for Starling: end
  crystals disappear the moment you hit them, so
  you can place the next one right away.
author: notKRISHNA007
license: MIT
source: "https://github.com/notKRISHNA007/Marlows-crystal-optimizer-starling"
icon: "https://raw.githubusercontent.com/notKRISHNA007/Marlows-crystal-optimizer-starling/refs/heads/main/icon.png"
image: "https://raw.githubusercontent.com/notKRISHNA007/Marlows-crystal-optimizer-starling/refs/heads/main/page/poster.png"
# screenshot:
#   - ""
#   - ""

download: "https://github.com/notKRISHNA007/Marlows-crystal-optimizer-starling/releases/latest"
---

An end crystal you hit normally stays in your way until the server answers. With this mod it disappears from your screen the moment you hit it, so you can aim and place past it right away.

- You can hit a crystal and place the next one in the same tick
- Quick hits go to the next crystal behind, also several in one tick
- A crystal is hidden only if your hit would really break it
- If the server rejects the hit, the crystal shows again after at most 30 ticks (1.5 seconds)

It is client-side: the server doesn't need the mod. Like the original, it tells the server that you use it, and a server can turn it off for its players. Check the rules of the server you play on.
