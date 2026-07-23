> [!NOTE]
> `4.0 Beta 19` has been tested on `26.1.2` and `26.2`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-18...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/70f0dbb...main
-->



## Fixes:

- Fixed an issue introduced in the previous test build regarding the migration of Entity Data to its own entity-sections - the data was only being read from the new config keys, not using old keys as fallback.