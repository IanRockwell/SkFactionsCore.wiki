**Freecam on Faction Servers**

Freecam (or otherwise known as Roam) is commonly found on most faction servers. Here's a brief overview of our version:

### Freecam
- You can player can enable Freecam using `/freecam` (Requires permission: fc.freecam)
- The distance they can travel while in freecam is completely configurable
- Players can only run commands specified in the config while in /freecam
- If the NPC at their original position takes damage they're kicked out and teleported back

![image](https://github.com/IanRockwell/SkFactionsCore/assets/143136750/5b3ee079-98c9-4fcb-bf91-546c64f6a392)

### Configuration
- You can customize all aspects of freecam in the `freecam.yml` configuration file.

That's the essential information about freecam. Enjoy less cheaters with this tool!

```
messages:
  freecam-mode-enabled: "&7You have successfully enabled &b&nFreecam Mode&7."
  freecam-mode-disabled: "&7You have successfully disabled &b&nFreecam Mode&7."
  cannot-interact: "&cYou are not allowed to interact with blocks in &nFreecam Mode&c."
  command-not-allowed: "&cThis command is not allowed while in &nFreecam Mode&c."
  kicked-out-of-freecam: "&cYou have been kicked out of &nFreecam Mode&c."
  went-out-of-range: "&cYou must stay within 300 blocks of your origin while in &nFreecam Mode&c."

freecam:
  max-distance: 300
  action-bar: "&aFreecam Enabled &8(&7{blocks} Blocks&8)"
  whitelist-commands:
    - "freecam"
    - "roam"