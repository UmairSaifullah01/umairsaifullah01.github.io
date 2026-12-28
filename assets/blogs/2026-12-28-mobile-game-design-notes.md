# Mobile Game Design Notes: 28 December 2026

The most interesting pattern today is familiar actions used as puzzle logic: printing, dispatching squads, and folding paper. These ten listings surfaced in our 26–28 December release scouting. Observations come from public store listings and release trackers, not hands-on testing. Dates and availability may differ by storefront. [Release tracker](https://apprankspy.com/reports/new-apps) · [December soft-launch archive](https://softlaunch.games/archive-2026-12.html).

## Three mechanics worth prototyping

### 1. Stamp: Overlap Order Puzzle

26 Dec • Android • GuRis · [Official Google Play listing](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.guris.stamp)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://play.google.com/store/apps/details?gl=us&amp;hl=en&amp;id=com.guris.stamp" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphb4e6n_4JSPJGXgNa4okIo3QWul9qCPZ6p2NIRyke900QNkrQE2jo46ftUGjTk_-Uj3WVZF0DD2Cb5WZryPzP-wyXhs6kIJ=w240-h480" alt="Stamp: Overlap Order Puzzle official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphaI_9H3IU-250-kChVfl91VtGKY1vf9pSvP7Qfi-UsnSk-gbGIU6a9TV1yXVLpt5fXFkhWNXX-ERLjnUk8rIiV5Tg1CMUo=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphaI_9H3IU-250-kChVfl91VtGKY1vf9pSvP7Qfi-UsnSk-gbGIU6a9TV1yXVLpt5fXFkhWNXX-ERLjnUk8rIiV5Tg1CMUo=w526-h296" alt="Stamp: Overlap Order Puzzle official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphYHQjlU5izAEd4GkF7FEOfyX1oeMlzb_qFi4aETIWFAFy82Lbaxbby8QSBiEyyUweXFJ7MesDyjeMYYa-ka9huBHGWXNQ=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphYHQjlU5izAEd4GkF7FEOfyX1oeMlzb_qFi4aETIWFAFy82Lbaxbby8QSBiEyyUweXFJ7MesDyjeMYYa-ka9huBHGWXNQ=w526-h296" alt="Stamp: Overlap Order Puzzle official screenshot 2" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
</div>

**Mechanic:** Drag stamps onto a grid to reproduce a target pattern. The order of opaque ink layers matters, and rotation, holes and mirrored stamps turn a familiar action into a sequencing problem.

**Prototype idea:** A crisp stamp impact, ink reveal and mismatch overlay would make each move readable. Prototype a small grid where each cell records the first ink applied; generate valid targets from stamp sequences and check solutions with a state-space solver.

### 2. Ninja x Block: Color Puzzle

27 Dec • Android • HALUDOS · [Official Google Play listing](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.haludos.ninjaxblock)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://play.google.com/store/apps/details?gl=us&amp;hl=en&amp;id=com.haludos.ninjaxblock" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphZE0PLSen7Rtt1Qyqk-I1S7C18EdPfX76al7JGa1M3XYzmOcNUyjVODGJeG7ueV4RMPuZB31bEdL259DRmOxhN2Awvo5w=w240-h480" alt="Ninja x Block: Color Puzzle official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphYYMRi_3molcksfbuKPmGzF9P6wOlzJ7RAuTP8myewpQoqHgQ4Bxi-6twaCV9wC3A3I_l_PWHKXEaD-hvI2fMva3qewTQ=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphYYMRi_3molcksfbuKPmGzF9P6wOlzJ7RAuTP8myewpQoqHgQ4Bxi-6twaCV9wC3A3I_l_PWHKXEaD-hvI2fMva3qewTQ=w526-h296" alt="Ninja x Block: Color Puzzle official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphawyu2v9LiNxBaK1BzkqwaVRdjcy4zhaU8EVZSb1tYW43Ff_2lJSFxRklJO7M8EfQk_TtrmMm1UNL0XoTS5jqEYlAYhWN0=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphawyu2v9LiNxBaK1BzkqwaVRdjcy4zhaU8EVZSb1tYW43Ff_2lJSFxRklJO7M8EfQk_TtrmMm1UNL0XoTS5jqEYlAYhWN0=w526-h296" alt="Ninja x Block: Color Puzzle official screenshot 2" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
</div>

**Mechanic:** Select front-of-queue boxes to release color-matched ninja squads against exposed blocks. Units that cannot reach targets occupy limited waiting positions, tying choice order to board exposure.

**Prototype idea:** Make departures, landings and block impacts distinct. Prototype a dependency graph for exposed faces, with a pooled squad animation and a predictable waiting-slot budget; show the next box and its unit count.

### 3. Fold Out: Paper Puzzle

26 Dec • iOS • Victor Schmitt · [Official App Store listing](https://apps.apple.com/us/app/fold-out-paper-puzzle/id6850489586)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://apps.apple.com/us/app/fold-out-paper-puzzle/id6850489586" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/d6/8c/48/d68c4882-dade-3a1f-a9ac-f4114c2b0641/Placeholder.mill/200x200Icon.ApSiOS01-75.jpg" alt="Fold Out: Paper Puzzle official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/dd/74/e2/dd74e250-058f-32e4-601a-957697a50e37/iphone-1.png/300x650bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/dd/74/e2/dd74e250-058f-32e4-601a-957697a50e37/iphone-1.png/300x650bb-60.jpg" alt="Fold Out: Paper Puzzle official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/d9/df/70/d9df7025-3306-381e-4048-f1baabc27dec/iphone-2.png/300x650bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/d9/df/70/d9df7025-3306-381e-4048-f1baabc27dec/iphone-2.png/300x650bb-60.jpg" alt="Fold Out: Paper Puzzle official screenshot 2" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:300px;object-fit:contain" /></a>
</div>

**Mechanic:** Fold paper across grid edges until its shape exactly matches the goal. The challenge is finding an efficient sequence rather than manipulating loose pieces.

**Prototype idea:** Prototype a discrete cell-mask fold first, storing both reflected position and layer order. Add a hinged sheet mesh, a subtle crease shadow and reversible undo only after the rules feel clear. Compare fewest-fold targets for depth.

## Seven more ideas to study

### 4. Peek Around

27 Dec • Android • Kite Games AS · [Official Google Play listing](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.kite.peekaround)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://play.google.com/store/apps/details?gl=us&amp;hl=en&amp;id=com.kite.peekaround" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphb0RIYYake_5A-dLSDKI4j8XW3VG1BSNmGNU_zxgxGssV0Yu_vBVpcWVt7Vz5anfGxUGzm7mmyzFL2e0uXkNIb0tIgtzBU=w240-h480" alt="Peek Around official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphYVwwnwICUE3qiXao7ZX-Ib21782tK0eVVYxDLClUQ9yqMdSW17Qsz0ReaKQQnRF7YWv13w2HfRNbjESx3a9dXt7hk0pOBL=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphYVwwnwICUE3qiXao7ZX-Ib21782tK0eVVYxDLClUQ9yqMdSW17Qsz0ReaKQQnRF7YWv13w2HfRNbjESx3a9dXt7hk0pOBL=w526-h296" alt="Peek Around official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Rotate a miniature 3D room to uncover differences hidden by viewpoints. The lesson: camera movement becomes part of the puzzle when occlusion is intentional; highlight found objects without revealing the remaining ones.

### 5. Claw & Clash: Auto Battler

27 Dec • Android • Yellow Bird Games · [Official Google Play listing](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.yellowbird.games.claw.clash)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://play.google.com/store/apps/details?gl=us&amp;hl=en&amp;id=com.yellowbird.games.claw.clash" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphYyNCqASl_V3Bv4d63DaNTIU2YVcncJpxakRHhcMu_c3_eQ5fGcPtFsfKqlXANWFogzPum16asZ-HeAatqVRjqc8aHiq8U=w240-h480" alt="Claw &amp; Clash: Auto Battler official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphZvvBhXEH-eoziBK4KvtdetBasTL2FgAmMJCuJi6I4_9ZjYkEVpTf42y_Ul2KhzLcrmYlf78FtHAkysyqk9YZ6hgKe_Xfs=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphZvvBhXEH-eoziBK4KvtdetBasTL2FgAmMJCuJi6I4_9ZjYkEVpTf42y_Ul2KhzLcrmYlf78FtHAkysyqk9YZ6hgKe_Xfs=w526-h296" alt="Claw &amp; Clash: Auto Battler official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** A physics claw collects equipment and essence to build a squad for automatic combat. The transferable idea is separating a tactile collection phase from the strategic assignment of its rewards.

### 6. Sortisserie: Sweet Sort Puzzle

27 Dec • iOS • Sorrel Games · [Official App Store listing](https://apps.apple.com/us/app/sortisserie-sweet-sort-puzzle/id6838906762)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://apps.apple.com/us/app/sortisserie-sweet-sort-puzzle/id6838906762" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/39/29/c3/3929c347-212e-8e67-b835-5004b23d867e/Placeholder.mill/200x200Icon.ApSiOS01-75.jpg" alt="Sortisserie: Sweet Sort Puzzle official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/da/2c/41/da2c4139-9a20-8d26-b3b4-45b8bcb83ce3/01-sort-sweet-treats.png/300x650bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/da/2c/41/da2c4139-9a20-8d26-b3b4-45b8bcb83ce3/01-sort-sweet-treats.png/300x650bb-60.jpg" alt="Sortisserie: Sweet Sort Puzzle official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Move pastries between ribbons, organizing matching flavors into boxes. A completed box tied with a bow is a natural progress reward; escalating constraints should be distinct from the food theme.

### 7. Happy Candy Sort

27 Dec • Android • New Story Inc. · [Official Google Play listing](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.nsapps.happycandysort)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://play.google.com/store/apps/details?gl=us&amp;hl=en&amp;id=com.nsapps.happycandysort" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphZHVLjXgLJ3ZR_OEgjYspRDZ_z-O8qof6znpuDSDvO2JJO4VVio5yC3AUpSm-7mOIY-um9fqg7gux7T81qm3vEAwOxXr0o=w240-h480" alt="Happy Candy Sort official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://play-lh.googleusercontent.com/pcsb/AEecphaYueJQ--0JIRMHCX_hyF7vfJFmD7wHf1LKv0OXpuVShsoJdoS50PGUEIya1dbeefUKg746xJDXP1c3jzbKIM9mMbyjHxxA=w526-h296" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphaYueJQ--0JIRMHCX_hyF7vfJFmD7wHf1LKv0OXpuVShsoJdoS50PGUEIya1dbeefUKg746xJDXP1c3jzbKIM9mMbyjHxxA=w526-h296" alt="Happy Candy Sort official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Sort candies on strings to fill jars, then reveal parts of a collection image. It illustrates how the same sorting action can support a different longer-term objective and how frozen or locked pieces create planning constraints.

### 8. Loot Smash: 3D Toy Puzzle

27 Dec • iOS • Streak Games · [Official App Store listing](https://apps.apple.com/us/app/loot-smash-3d-toy-puzzle/id6851780689)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://apps.apple.com/us/app/loot-smash-3d-toy-puzzle/id6851780689" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/6c/f2/00/6cf2008f-3104-1084-787e-d2028afa9124/Placeholder.mill/200x200Icon.ApSiOS01-75.jpg" alt="Loot Smash: 3D Toy Puzzle official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/1d/83/97/1d839746-d9e5-0803-b6e9-ded15ba94d9c/01.png/300x650bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/1d/83/97/1d839746-d9e5-0803-b6e9-ded15ba94d9c/01.png/300x650bb-60.jpg" alt="Loot Smash: 3D Toy Puzzle official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Break cartoon objects with a mallet to reach level goals. Study differing feedback for glass-like, ceramic and soft objects, with controlled debris and directional impact.

### 9. Holy Sushi!

28 Dec listing • iOS • Cosmo Japan · [Official App Store listing](https://apps.apple.com/us/app/holy-sushi-%E5%A0%80%E5%AF%BF%E5%8F%B8/id6834720487)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://apps.apple.com/us/app/holy-sushi-%E5%A0%80%E5%AF%BF%E5%8F%B8/id6834720487" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/fb/07/b2/fb07b2bf-6c61-df4a-570a-1ccf03c627da/Placeholder.mill/200x200Icon.ApSiOS01-75.jpg" alt="Holy Sushi! official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/3b/36/17/3b3617c0-dc65-2770-74d8-672c3c05f026/IMG_0082.png/643x289bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/3b/36/17/3b3617c0-dc65-2770-74d8-672c3c05f026/IMG_0082.png/643x289bb-60.jpg" alt="Holy Sushi! official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Assemble sushi orders for three customers using limited preparation plates and manage waiting time and combinations. The key design tension is choosing which order to finish before a deadline.

### 10. Moontails

28 Dec • iOS • Boyang Huang · [Official App Store listing](https://apps.apple.com/us/app/moontails/id6840729374)

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:flex-start;margin:16px 0">
<a href="https://apps.apple.com/us/app/moontails/id6840729374" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/0d/b0/8c/0db08c7b-f73f-4ec8-2182-4fdf05e26974/Placeholder.mill/200x200Icon.ApSiOS01-75.jpg" alt="Moontails official app icon" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:80px;height:auto;max-width:100%;max-height:80px;object-fit:contain" /></a>
<a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/0b/fd/29/0bfd299c-ba36-d273-81e8-17e6a98f9968/en-1-karte.jpg/300x667bb-60.jpg" target="_blank" rel="noopener noreferrer" style="display:inline-block;max-width:100%"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/0b/fd/29/0bfd299c-ba36-d273-81e8-17e6a98f9968/en-1-karte.jpg/300x667bb-60.jpg" alt="Moontails official screenshot 1" loading="lazy" decoding="async" style="display:block;margin:0;border-radius:12px;width:auto;height:auto;max-width:100%;max-height:220px;object-fit:contain" /></a>
</div>

**Mechanic:** Raise foxes, unlock illustrated regions and collect rewards over time. For puzzle developers, the lesson is tying repeatable short sessions to visible collection growth rather than adding arbitrary currencies.

## What I would build first

Stamp is the strongest small prototype because its puzzle state is compact and testable. Build a dozen solvable levels with a clear preview of each stamp, then test whether players can infer layer order without a long tutorial. Ninja x Block is the second choice for stronger visual spectacle; Fold Out offers a clean spatial-logic alternative. Keep each prototype mechanically distinct before investing in content or progression.
