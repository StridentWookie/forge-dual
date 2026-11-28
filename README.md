# Forge Dual

An unofficial build of [Forge](https://github.com/Card-Forge/forge) for dual-screen Android handhelds such as the AYN Thor.
The battlefield stays on the top screen; the bottom screen shows:

- your hand, battlefield (with lands grouped and combat marked), command zone, graveyard, exile, the stack and the game log
- Forge's prompts, buttons and pop-up windows
- a home panel with quick-start buttons and recent results
- a deck dashboard while you build decks, and the current pack with your picks' curve and colours while you draft
- an Adventure status panel (life, gold, shards, deck, equipped items and quests) on the Adventure map
- an in-app browser for importing decks from Moxfield and Archidekt
- a built-in updater: the home panel checks this repository's latest release and installs it with one tap

It installs next to the official Forge app (package `forge.app.dual`) and keeps its own data.

## How builds work

`patches/forge-dual.patch` holds every change on top of official Forge.
Every Monday, GitHub Actions takes the latest Forge, applies the patch, builds and signs an APK, and publishes it as a release.
If Forge and the patch are unchanged, no new release is made.
If the patch stops applying to a newer Forge, that week's build fails and the previous release keeps working.

To build right away, open the **Actions** tab, choose **Build Forge Dual** and press **Run workflow**.

## Licence

Forge is licensed under the GNU GPL v3, and so is this patch. Each release notes the exact Forge commit it was built from;
that commit plus `patches/forge-dual.patch` is the complete source for the release.
