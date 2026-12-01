# Donkr — Welcome to the Farm 🫏

## Every farm has room for a few more friends

Honse Farm is a place full of beautiful horses, each with its own personality, style and story. Somewhere among the pastures, there might even be a rare unicorn — although nobody seems quite sure where it is hiding.

Now we are opening the gates to welcome some new friends: donkeys!

Donkeys are intelligent, curious, dependable and wonderfully individual animals. Popular culture does not always give them the credit they deserve, but here on the farm, they are just as welcome and valued as horses.

The name **Donkr** is a little affectionate farm-themed humour, not a judgement of other synchronization projects or their communities. Every farm animal belongs, and every community brings something of its own to the pasture.

## What is Donkr?

**Donkr is a companion plugin for Honse Farm, a synchronization client for Final Fantasy XIV.** It is designed to bring multiple appearance synchronization networks together through one application, allowing players to manage their connections without juggling a separate interface for every network.

Honse Farm provides the shared synchronization engine, appearance management, local content storage and performance tools. Donkr handles the connections to external synchronization networks, translating their protocols and keeping their individual authentication and permissions separate.

The networks in the project's scope include:

- **Honse** — the farm itself, through the Honse Farm client.
- **Lightless**, **Snowcloak** and **PlayerSync** — the additional networks Donkr aims to bring into the pasture.

Support and feature completeness vary by network and release. Some integrations are still experimental or under development.

## What are we working towards?

- One familiar interface for managing pairs, permissions and synchronization activity.
- Shared local content storage, reducing unnecessary duplicate downloads and files.
- More intelligent transfer scheduling and memory management.
- Optional texture and resource optimizations designed to preserve appearance quality and improve in-game performance.
- A smoother experience in everyday gameplay, crowded venues, combat and GPose.

These are development goals, not every feature is already available. Original content and optimized variants remain distinguishable, and automatic optimization never modifies installed mods.

## What's new around the farm?

The two companions have different jobs, so we've given each its own little corner of the farm to explain what has changed:

- [Honse — improvements to the shared client](HONSE-CHANGES.md): the original client foundations, shared storage, performance work, texture experiments and the experience we're working towards.
- [Donkr — improvements to the companion](DONKR-CHANGES.md): how the bridge has grown into a more integrated way to manage external networks, with provider-specific safeguards and troubleshooting tools.

Both pages distinguish implemented features, experiments and future ambitions. A feature being present in a tester build is not the same as it being fully tested or approved for release.

## Visiting the farm

Donkr and Honse Farm are distributed together through this custom Dalamud plugin repository.

1. Open Dalamud settings with `/xlsettings`.
2. Go to **Experimental → Custom Plugin Repositories**.
3. Add the following repository URL:

   ```text
   https://raw.githubusercontent.com/obscure-crescent/donkr/main/pluginmaster.json
   ```

4. Save the settings and open the plugin installer with `/xlplugins`.
5. Install compatible, matching versions of **Honse Farm** and **Donkr**. Required appearance plugins, such as Penumbra and Glamourer, must be installed separately as appropriate.
6. Configure only the synchronization networks you wish to use, with your own authorized accounts.

The repository serves the versions that have actually been published. A newer development candidate may still be waiting for testing and approval.

## Finding your way around

Honse is your usual home for pairs, permissions and everyday synchronization. Donkr's `/honsebridge` window offers connection controls and local diagnostics, including texture experiments that can be used without a logged-in character when local storage is ready. Some actions depend on a supported provider, a live game session and the required appearance plugins.

If something doesn't look quite right, include the two plugin versions and a sanitized report from Donkr's local diagnostics. The loopback troubleshooting endpoint, when enabled, is `http://127.0.0.1:17846/diagnostics/v1/all`. Please review reports before sharing them; don't post credentials or private account details.

## A little patience while the farm grows

This project is under active development. Tester builds may contain bugs, incomplete features or compatibility issues. Please back up your settings, avoid running duplicate versions of the same plugin, and report problems with the relevant plugin versions and sanitized diagnostic information.

Donkr does not merge accounts, override another network's permissions or replace its servers. Each synchronization community retains its own identity, rules and infrastructure. This is an independent integration project; compatibility does not imply official affiliation or endorsement by the other projects.

## A thank-you to the people who planted the first seeds

Donkr is developed by **Dorbian**. Our modified Honse client builds on [Astraea's Honse Farm](https://git.honse.farm/astraea/honse-farm), which in turn builds on Mare Synchronos. We keep the original Honse attribution and existing copyright and license notices. Thank you to the people behind those projects and the appearance plugins that make this possible.

The software is distributed under AGPL-3.0 with the applicable third-party notices. Published builds must provide their corresponding source; private build candidates are not publication approval.

## One farm, many friends

Whether you are a horse, a donkey or that elusive unicorn, there is room for you in the pasture.

Different animals. Different communities. One welcoming farm. 💜
