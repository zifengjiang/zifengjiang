**English** | [中文](README.md)

# zifeng

Mostly writing Swift — building native tools I actually use every day, and occasionally tinkering with infrastructure. Less interested in feature checklists than in keeping data local-first, instant offline, and faithful down to the last frame of a spring curve.

[![Swift](https://img.shields.io/badge/Swift-6.0-27272A?style=flat-square&logo=swift&logoColor=DCE149&labelColor=18181B)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-%2B_UIKit-27272A?style=flat-square&logo=apple&logoColor=DCE149&labelColor=18181B)](https://developer.apple.com/xcode/swiftui/)
[![SQLite](https://img.shields.io/badge/SQLite-GRDB-27272A?style=flat-square&logo=sqlite&logoColor=DCE149&labelColor=18181B)](https://github.com/groue/GRDB.swift)
[![iOS](https://img.shields.io/badge/iOS-26%2B-27272A?style=flat-square&logo=apple&logoColor=DCE149&labelColor=18181B)](https://developer.apple.com/ios/)

---

## Featured · [imink](https://github.com/zifengjiang/imink)

A native iOS companion app for *Splatoon 3* — keeping battle logs, Salmon Run shifts, live stage rotations, and weapon analytics in a fast, offline-capable pocket archive.

> SplatNet 3 only keeps your last few dozen matches; the thousands after that belong in your own SQLite — instant, offline, yours.

<table>
  <tr>
    <td align="center">

<a href="assets/home.png"><img src="assets/home.png" width="260" alt="imink Home: live stage schedules and 50-match win/loss matrix" /></a>
<sub>**[Home](assets/home.png)** · Live stage rotations &amp; 50-match W/L matrix</sub>

</td>
    <td align="center">

<a href="assets/battles.png"><img src="assets/battles.png" width="260" alt="imink Battles: shift summaries and turf ink ratio bars" /></a>
<sub>**[Battles](assets/battles.png)** · Shift summaries, turf ratio bars &amp; KDA</sub>

</td>
  </tr>
  <tr>
    <td align="center">

<a href="assets/coop.png"><img src="assets/coop.png" width="260" alt="imink Salmon Run: Eggsecutive VP grades and wave progress" /></a>
<sub>**[Salmon Run](assets/coop.png)** · Grade trends, wave clear bars &amp; Golden Eggs</sub>

</td>
    <td align="center">

<a href="assets/me.png"><img src="assets/me.png" width="260" alt="imink Me: offline player nameplate and top weapons" /></a>
<sub>**[Me](assets/me.png)** · Offline nameplate, rolling win-rate deltas &amp; top weapons</sub>

</td>
  </tr>
</table>

### Interaction Study: Single-Object Morphing Dock

<table>
  <tr>
    <td align="center" width="360">

<a href="assets/dock-morph.gif"><img src="assets/dock-morph.gif" width="320" alt="imink single-object Liquid Glass dock morph animation" /></a>
<sub>**[Dock Morph Recording](assets/dock-morph.gif)** · Re-tap active tab to morph into an inline filter</sub>

</td>
    <td valign="middle">
      No half-screen modal sheet breaking focus — tap the active root tab a second time and the live <code>UITabBar</code> capsule grows upward in place into a flat mode filter card.<br /><br />
      The resting bar stays a real 120Hz system <code>UITabBar</code>; during morphing, <code>UIGlassEffect</code>, an inverse-corner union mask, and <code>CADisplayLink</code> drive per-frame cross-blur, handing back to the live bar on the exact settling frame with zero offscreen-snapshot flicker.
    </td>
  </tr>
</table>

### Under the Hood

- **Hybrid UIKit Shell + SwiftUI Content**: 90+ data-dense views stay declarative in SwiftUI, while the bottom dock shell, gesture arbitration, and spring morphing drop down to native UIKit (`UITabBarController` + `UIViewPropertyAnimator`) where 120Hz touch physics matter most.
- **Local-First SQLite Engine (`GRDB`)**: Every battle, Salmon Run wave, player nameplate, and stage/weapon record is persisted locally in SQLite with shift-grouped queries, compound filters, a soft-delete trash bin, and portable `.zip` backup/restore.
- **Custom SplatNet 3 Client & Resilient Sync**: Built on a lightweight `InkMoya` networking layer with multi-mirror persisted GraphQL hash updates, persisted `Retry-After` cooldown guards for `429` rate limits, and structured sync diagnostics instead of silent failures.
- **Live Activities, Stage Subscriptions & Game Typography**: Tracks live stage rotations, streams sync progress to Dynamic Island and Lock Screen via `ActivityKit`, pairs with a single-slot in-app pill queue (`IndicatorsKit`), and tunes line metrics across 10+ localized languages.

---

Source code and build instructions live at **[zifengjiang/imink](https://github.com/zifengjiang/imink)**. More tools and experiments can be found in the **Pinned** repositories below.
