# The Legendary Starfy (GBA) – English Patches

English patches for all three Starfy games on the Game Boy Advance. **Patches only, no ROMs included.** You'll need your own legally dumped cartridge.

## Quick start

Grab the patches from the [latest release](https://github.com/Pat227-spc/stafy-patches/releases/latest).

| Game | Patch file | Japanese ROM needed |
|---|---|---|
| Starfy 1 (v1.0.6) | `Starfy.1.Eng.v1.0.6.bps` | Densetsu no Stafy (Japan) |
| Starfy 2 (v1.0.2) | `Starfy.2.Eng.v1.0.2.bps` | Densetsu no Stafy 2 (Japan) |
| Starfy 3 (v1.0.7) | `Starfy.3.Eng.v1.0.7.bps` | Densetsu no Stafy 3 (Japan) (Rev 1) |

How to patch:

1. Download the `.bps` patch for your game.
2. Open a BPS patcher: [Floating IPS (Flips)](https://github.com/Alcaro/Flips) or the [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) website.
3. Pick your clean Japanese ROM, then the patch.
4. Apply and play the patched ROM in your emulator or flashcart.

It should also work on flash carts like the EZ-Flash. Starfy 2 v1.0.2 is a 16 MB ROM, the same size as the Japanese cartridge (earlier versions were 32 MB), so it can load on a **Supercard SD**. It has been confirmed to boot and save on a Supercard. On a Supercard, leave the patcher's restart and save-states (real-time save) options off, and use the game's normal save. Those two options white-screen Starfy 2, and they do the same on the original Japanese ROM.

**Starfy 2 save warning:** v0.9.9 and later use a 16 MB ROM layout that is different from earlier versions. Updating from v0.9.8 or earlier could corrupt or break save data. Please back up your `.sav` file before you update. If you'd rather not risk your save, you can stay on v0.9.8, which is still on the [releases page](https://github.com/Pat227-spc/stafy-patches/releases). Saves from v0.9.9 should carry over.

BPS checks the base ROM, so if you pick the wrong one it will refuse to patch. Save type is SRAM 32 KB for all three games.

**Found a bug?** Spotted a typo, or a patch won't apply? We'd love to hear about it on [GitHub issues](https://github.com/Pat227-spc/stafy-patches/issues).

**Want to build on it?** Our source is open at [stafy-source](https://github.com/Pat227-spc/stafy-source), and we'd love to see forks, improvements, or new projects built on our work. Pull requests and forks are welcome; we just ask that you keep crediting the original translators.

**Note on AI:** We use AI whenever and however possible to make life easier and move faster — mainly for coding, tooling, and checking text, alongside earlier fan translations and manual edits. That applies only to our own work; we can't speak for how any earlier translators or contributors made theirs.

## Credits

All credit goes to the translators and hackers who came before us. This is simply an assembly of their work, including the translations we used. We have no desire to take credit for it.

Every credit below links to the creator's original release and says where we got it and when.

- **Megahog2014 / Starfy Translation Team** – Starfy 1 English translation (v1.1), plus the Starfy 2 translation project and scripts.
  - Starfy 1: [romhacking.net #7057](https://www.romhacking.net/translations/7057/) (released there September 23, 2023, per the [Starfy Wiki](https://starfywiki.org/wiki/Fan_translations_of_The_Legendary_Starfy_series)).
  - Starfy 2: [Megahog2014/Densetsu_no_Starfy_2_Translation_ENG](https://github.com/Megahog2014/Densetsu_no_Starfy_2_Translation_ENG) on GitHub (first uploaded 2024-08-30; we used the latest commit `de569ee`, dated 2024-10-24).
- **Starfy 1 translation (Starfy Translation Team):** Higsby (original translation), pablitox (original hacking), wowjinxy (graphics: text GFX and English font), Megahog2015 (graphics), EvieMelody / EvieMelodylvsoulmate4ever (production). Same release as above: [romhacking.net #7057](https://www.romhacking.net/translations/7057/), September 23, 2023.
- **SomeUselessTranslations (AUselessMage)** – the complete Starfy 2 script, and the script Dimedime's Starfy 3 patch is based on. Taken from their translated playthrough videos on [YouTube](https://www.youtube.com/channel/UCxEXgKEbCgTI6jsKuzNAANw): [Starfy 2 playlist](https://www.youtube.com/playlist?list=PLA7NjZIk-WKX6E8fTEwiEtI3XlpZy2CQm), [Starfy 3 playlist](https://www.youtube.com/playlist?list=PLA7NjZIk-WKU2AeHgbKGhDb7ZvQ3Y79xy), [Starfy 4 playlist](https://www.youtube.com/playlist?list=PLA7NjZIk-WKXtputhikW1T_eVPxJNCHMR) (Starfy 3 videos started in 2022, per the Starfy Wiki). Starfy 2 also uses their script and translator notes posted on Reddit in [r/thelegendarystarfy](https://www.reddit.com/r/thelegendarystarfy/) (for example the [post-game World 9 translation](https://www.reddit.com/r/thelegendarystarfy/comments/r2b0pc/starfy_2_post_game_world_9_translation/)); v0.9.7 and later used them for an English polish pass.
- **Dimedime** – The Legendary Starfy 3 English patch v1.0, released in 2024. We got it from the [RetroAchievements RAPatches repository](https://github.com/RetroAchievements/RAPatches/blob/main/GBA/Translation/English/7270-DensetsunoStafy3-English.zip) (`GBA/Translation/English/7270-DensetsunoStafy3-English.zip`, added there 2024-05-19). The patch file inside is dated 2024-05-17. As far as we know, that's where it was first published; the [Starfy Wiki](https://starfywiki.org/wiki/Fan_translations_of_The_Legendary_Starfy_series) links to the same file.
- **Luckylodeon98** – Starfy 2 graphics and VWF integration, World 5-3 fruit puzzle art and English clue chain. From [Luckylodeon98/Densetsu_no_Starfy_2_Translation_ENG](https://github.com/Luckylodeon98/Densetsu_no_Starfy_2_Translation_ENG) on GitHub (a fork of Megahog2014's project; we used commit `dbfd7cc`, dated 2026-10-15).
- **Autumchild (@Autumchild)** – Starfy 4 (DS) English Let's Play subtitles ([YouTube series](https://www.youtube.com/playlist?list=PLaln0JC7Av9_Pu8Wf0xQ3cLb1Mt3BUnJO)) and [public translation script (Google Doc)](https://docs.google.com/document/d/1dR6kEi3odG7KLu4MiYOImXf9qFFvAotUju4vx6Xfsno).
- **eadmaster & Kolbie5874** – Starfy 4 (DS) [`ezrominject` example script, tools, and graphics](https://github.com/eadmaster/ezrominject/tree/main/examples/Stafy%204%20NDS) (GPL-2.0) and eadmaster's [RetroSubs opening subtitles](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs/Densetsu%20no%20Stafy%204%20(Japan).retrosub).
- **EASTWOOD2002** – English *The Legendary Starfy 4* title logo ([LaunchBox Forums](https://forums.launchbox-app.com/topic/70667-more-cleaned-up-media/page/17/#comment-441304)).
- **Starfy Wiki contributors, NessEggman, and Mykas0** – Starfy 4 reference material: [Starfy Wiki text dump](https://www.starfywiki.org/wiki/Densetsu_no_Starfy_4/Text_dump), [NessEggman's Tobira Majin guide](https://gamefaqs.gamespot.com/ds/930290-densetsu-no-starfy-4/faqs/48112), and [Mykas0's FAQ/Walkthrough](https://gamefaqs.gamespot.com/ds/930290-densetsu-no-starfy-4/faqs/42410).
- **RayCarrot** – the Starfy 2 VWF (variable-width font) code, "Starfy2 VWF Patch by RayCarrot with assistance from Normmatt". From [`asm/VWF/VWF.asm`](https://github.com/Megahog2014/Densetsu_no_Starfy_2_Translation_ENG/blob/main/asm/VWF/VWF.asm) in Megahog2014's Starfy 2 project (in its first upload, 2024-08-30). RayCarrot's GitHub: [github.com/RayCarrot](https://github.com/RayCarrot).
- **Normmatt** – helped with the Starfy 2 VWF (see above), and did the original Starfy 1 VWF and text insertion work (2012 or earlier, per the [Starfy Wiki](https://starfywiki.org/wiki/Fan_translations_of_The_Legendary_Starfy_series)). Original Starfy 1 project: [Normmatt/Densetsu-no-Stafy-GBA-Translation](https://github.com/Normmatt/Densetsu-no-Stafy-GBA-Translation) on GitHub (2014-08-11 to 2019-02-14).
- **taserak** – English pixel title logos for the Starfy 1, 2 and 3 title screens ([PR #6](https://github.com/Pat227-spc/stafy-patches/pull/6) and the updated logos with a clearer "THE" in [PR #8](https://github.com/Pat227-spc/stafy-patches/pull/8), [github.com/taserak](https://github.com/taserak), 2026).
- Earlier English Starfy 2 logo concept by **EASTWOOD2002** ([LaunchBox forums](https://forums.launchbox-app.com/topic/70667-more-cleaned-up-media/page/17/#comment-441299), 2023).
- **Thanks:** Giantbomb64 for bug hunting: reported the World 2-1 crash in [issue #1](https://github.com/Pat227-spc/stafy-patches/issues/1) (2026-10-30). KaroNiko — SuperCard testing and white-screen reports (Starfy 2). u/ComicGamerDragon for suggesting the English Starfy 2 title logo. Thanks to the player who reported the post-game Treasure Perfect screen in [issue #7](https://github.com/Pat227-spc/stafy-patches/issues/7). [MelodyStar](https://github.com/TDStrider) for bug hunting: reported the Starfy 3 Accessories menu showing wrong names in [issue #9](https://github.com/Pat227-spc/stafy-patches/issues/9) (2026-12-09).
- More on the fan translations: [Starfy Wiki](https://www.starfywiki.org/wiki/Fan_translation)

Tools: armips (Kingcom and contributors), Floating IPS (Alcaro and contributors), Atlas (Klarth), LZSS (CUE), Normmatt's VWF/text insertion tool, mGBA (endrift), NanoBoyAdvance (fleroviux), VisualBoyAdvance-M, Wine, Python, NumPy, SciPy and Pillow. Full contributor lists are in [stafy-source](https://github.com/Pat227-spc/stafy-source).

Starfy is (c) Nintendo / TOSE. Not affiliated with Nintendo. English box art in `boxart/` is fan-edited from the original Japanese covers; art (c) Nintendo / TOSE. Japanese retail front scans are in `boxart/Japanese-originals/source/` (see the README there). They are community-hosted references, not official masters, and they are not covered by the sharing note above.

**Sharing:** Feel free to share, mirror or republish these patches anywhere, in any form. All we ask is that the original translators, contributors and modders listed above keep their credit.

If you're one of the original authors and want your name changed or removed, or your work taken out, open an issue and it will be honored promptly. No questions asked.

## Box art

`boxart/` has more than one English set. Choose whichever you like.

- **omega_mog/taserak** – English GBA covers at the top of `boxart/` (`starfy-1-gba-box-eng.png`, `starfy-2-gba-box-eng.png`, and `starfy-3-gba-box-eng.png`). Earlier covers are in `boxart/older/`.
- **u/ComicGamerDragon** – US-style covers and Slot cfw cart labels in `boxart/ComicGamerDragon/`. The covers were sourced by him from the LaunchBox Games Database. The cart labels were cropped and made by him for Slot's Cart Studio. Posted on r/thelegendarystarfy on November 7 and 8, 2026 ([covers and labels](https://www.reddit.com/r/thelegendarystarfy/comments/1xqnr9j/gba_starfy_covers_labels_for_launchers_frontends/), [Slot cart labels](https://www.reddit.com/r/thelegendarystarfy/comments/1xrhhmn/starfy_cart_labels_for_slot_cfw/)).

## Technical stuff

**Japanese ROM CRC32**
- Starfy 1: Densetsu no Stafy (Japan) – `FAE94C8B`
- Starfy 2: Densetsu no Stafy 2 (Japan) – `EA73EB54`
- Starfy 3: Densetsu no Stafy 3 (Japan) (Rev 1) – `2D6E4C3B`

Full technical details and checksums: see the [release notes](https://github.com/Pat227-spc/stafy-patches/releases) / [stafy-source](https://github.com/Pat227-spc/stafy-source).

Changelog: see the [releases page](https://github.com/Pat227-spc/stafy-patches/releases).

## Checksums

<details>
<summary>SHA-256 / SHA1 / CRC32 for base ROMs, patches and patched results</summary>

The release also includes `SHA256SUMS.txt` and `SHA1SUMS.txt` (check all patches at once with `sha256sum -c SHA256SUMS.txt` or `sha1sum -c SHA1SUMS.txt`) and `README.txt` (a copy of this page). Check a single file with `sha256sum <file>`, `sha1sum <file>` or `certutil -hashfile <file> SHA256`. If anything doesn't match, please open an issue.

**Base ROMs**

| Game | Base | CRC32 | SHA1 |
|---|---|---|---|
| Starfy 1 | Densetsu no Stafy (Japan) | FAE94C8B | 75f6297f42c41e2a6d108de9a372308ad2df6a9c |
| Starfy 1 (alt) | Starfy Translation Team v1.1 English ROM | F7CB8EE3 | 79c4f1847dace4efceecff0a211cf341ad372808 |
| Starfy 2 | Densetsu no Stafy 2 (Japan) | EA73EB54 | 8322867cc4369307048deb20a8bb16c3dd0910df |
| Starfy 3 | Densetsu no Stafy 3 (Japan) (Rev 1) | 2D6E4C3B | dae5354bfe4ccafc92d22b1389265dbf1f79b636 |
| Starfy 3 (alt) | Dimedime v1.0 English ROM | 850B4137 | 179920be4a0ae5ed60137103deca4a760811517b |

MD5: Starfy 1 `06ed08799b2f163076fe9fc0cfe65a4c`, STT v1.1 `43c29e64c16e26f3f0dae33120c9430d`, Starfy 2 `0635251b85657f9c1de295546da09aeb`, Starfy 3 `ee4fbcec249a68b796be491f56ffe03d`.

**Patches**

| Patch file | SHA-256 | SHA1 |
|---|---|---|
| Starfy.1.Eng.v1.0.6.bps | ab98f203477b821b67503896e3c02a646576d9439932da9a932fd51d8f62e354 | ddab88e7b625bfb3902bca3b5a21457a8828bb89 |
| Starfy.1.Eng.v1.0.6.STT.v1.1.base.bps | 256e0bf7ab77e7b524a3cd84bda5af58a8e8d4b9f2a6a181e5e4abf871e9b798 | c93a258d4bb0db4b230dd497e2bcbb3a7973320a |
| Starfy.2.Eng.v1.0.2.bps | 0d68536b04f14dced85b256a1e24d2db03bc7c608c23c892249fac0dae9a1f01 | 5e3d64df9c28b874c08c4c4771663f0046b6ff3b |
| Starfy.3.Eng.v1.0.7.bps | 9abb126033b65340e27498ec5f5341e2bd860c2276c28cec71517280ab1b630d | f0504b426728566d659508e1527933338ac81d99 |
| Starfy.3.Eng.v1.0.7.Dimedime.v1.0.base.bps | 347af1435886279a54a268ec3e8036f777e28d3d19987c6206eece54cd1a8d55 | dd1a9305f9e3c8f538f0d1dbbd20f283a0a6aa4a |

**Patched results**

| Game | CRC32 | SHA1 |
|---|---|---|
| Starfy 1 Eng v1.0.6 | E72E4016 | a0e75d837abe1657a720dd5d8a96b4014e9d75df |
| Starfy 2 Eng v1.0.2 (16 MiB) | 3373EB1A | ac7a0722e523ed1f4d232c71693b25081eb06d1b |
| Starfy 3 Eng v1.0.7 | A1D8D0FC | 26e86b67bf773935afdb7b90ccaa2377f615cad4 |

</details>

Thank you for playing!
