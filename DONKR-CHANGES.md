# Donkr — a few more friends at the gate 🫏

[Back to the farm](README.md) · [Honse's improvements](HONSE-CHANGES.md)

Donkr is developed by **Dorbian**. Rather than being another independent appearance engine, it started as a bridge to bring additional synchronization networks into Honse. The internal plugin identity is still `HonseFarm.Bridge`; the friendly Donkr name and donkey icon are the welcome sign. This is a companion created for the independent Honse extension project, not a renamed upstream Lightless, Snowcloak or PlayerSync client.

This page follows the bridge from its early connection and overlap tools to the matched Donkr 0.5.98 / Honse 0.9.106 source candidate. It summarizes implemented changes and experiments rather than promising every integration is finished.

## Opening the gates, one network at a time

Lightless has direct connection and protected remembered-login support, explicit Lightfinder discovery, provider-scoped pairs and permission controls, and supported syncshell actions. Its incoming appearance conversion, file metadata preflight, verified file transfer and shared cache admission have grown into guarded single-actor appearance previews and opt-in automatic synchronization experiments. Outgoing local-player appearance conversion and ASCF uploads have also been implemented for the supported Lightless path. Network-specific behavior, permissions and account ownership remain separate.

Snowcloak has direct account setup and read-only connection work, including saved-key handling and refusal diagnostics. PlayerSync has existing-key preparation and provider visibility groundwork. These integrations are not at Lightless's feature level; full pairing, transfer and appearance support should not be assumed. No server changes, account merging or permission bypasses are required or intended.

## Fewer gates to open by hand

Donkr now shares provider data with Honse's Home, Individuals, permissions, notifications and syncshell interface instead of requiring a separate dashboard for everything. Provider-specific configuration and startup controls remain independent. External-only local setup is available without requiring a Honse network login. Session generation checks, bounded background snapshots and incremental discovery help keep stale data out of the interface. Some features remain unavailable depending on the provider and game session.

## Bringing the right tools to the field

The bridge translates supported network data and uses Honse's cache, shared slots and appearance helpers rather than building a second synchronization engine. Transfer preflight, explicit limits, checked format and hash verification, and guarded actor binding help prevent incomplete or stale work from being applied. Experimental external previews support selected player resources, Glamourer and Customize+ operations, with cleanup and rollback safeguards. Full multi-actor application, complete dependency validation and unrestricted provider parity are still work in progress.

The `/honsebridge` Local diagnostics panel also gives access to Honse's offline texture inventory, disposable mip and BC7 trials, persistent mip and BC7 storage and aggregate performance counters. It does not authorize appearance changes just because a test generated a file. The local read-only diagnostics endpoint is intended to make troubleshooting easier without exposing credentials.

## A tidy little delivery wagon

Matched tester builds produce separate installable Honse and Donkr archives, an absolute-URL repository manifest, icons, hashes and license notices. Successful normal builds are designed to stage a verified private Latest copy before promotion. The matched distribution includes these three public-facing Markdown pages to the distribution and identifies Donkr's author as Dorbian in the plugin manifest. Publication remains an explicit operator decision, with corresponding-source and dependency checks. A local build is not proof of an approved or published release.

## More friends, not fewer safeguards

We're working towards broader provider support, shared verified optimization, safer oversized appearance retries and a consistent synchronization experience across networks. We want improvements in Honse's shared engine to benefit all supported providers, without pretending that independent communities are the same service. Incoming-sync-only transformation effects and smooth appearance replacement are still under development.

Different animals, different networks, and one welcoming farm. 💜
