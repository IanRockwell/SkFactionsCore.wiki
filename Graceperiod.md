**Graceperiod on Faction Servers**

Graceperiod is commonly found on most faction servers. Here's a brief overview of our version:

### Freecam
- Can be enabled with `/grace start` and disabled with `/grace end` (Requires permission: fc.grace.admin).
- All explosions are cancelled while graceperiod is active and enabled.
- Configure the length of the graceperiod, in which it will automatically expire after the duration is up.
- Configure all messages

![image](https://github.com/IanRockwell/SkFactionsCore/assets/143136750/5252448f-0457-4959-9405-7ec20b32479c)
![image](https://github.com/IanRockwell/SkFactionsCore/assets/143136750/955c4e10-bd70-4fb7-852f-4c439179f8d4)

### Configuration
- You can customize all aspects of the graceperiod in the `grace.yml` configuration file.

That's the essential information about graceperiod. Enjoy a better server with this feature!
```
messages:
  grace-countdown-command: "&eThe &nGrace Period&e will end in &b{time}&e."
  grace-not-active-command: "&eThe &nGrace Period&e is currently &cInactive&e."
  grace-ended-announcement: "&7\n&c&lGRACE PERIOD HAS ENDED\n&7Explosions are now enabled!\n&7"
  grace-started-announcement: "&7\n&a&lGRACE PERIOD HAS STARTED\n&7Explosions will be disabled for the next &n7 days&7.\n&7"

grace:
  length: "7 days" # How long the grace period is from when /grace start is run.