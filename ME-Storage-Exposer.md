# ![ME Storage Exposer](./assets/exposer.png) ME Storage Exposer

New with 1.7.0, the **ME Storage Exposer** exposes **every single stored stack** from the network through Capabilities, providing direct access to storage for any third-party (pipes, filters, etc). Capabilities are instantiated on-demand.

There's no limit to how many different stacks can be exposed at once (for now, see Filtering). Use at your own risk.

At this point, only **items** and **fluids** are supported.

## Filtering

While the Exposer itself doesn't provide filtering, it can be filtered using sub-networks. For example, Exposers can be used together with OreDict Storage Buses set to `ore*` to expose all ores from the main network.

This behavior, however, is broken on the Applied Energistics 2 side, and should not be relied on until [AE2-UEL#384](https://github.com/AE2-UEL/Applied-Energistics-2/pull/384) is merged.

As a less efficient workaround, it's possible to filter by ore dictionary using Ore Dictionary Filters from [GTCEu](https://www.curseforge.com/minecraft/modpacks/gregtech-community-pack). This **will** scan through all stored items, however!