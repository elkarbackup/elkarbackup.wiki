# Roadmap

## 1.3.x
* Multiple backup locations #157
* API for everything #260
* Maybe: Run multiple backups at a time #176

## 1.2.x
* ~~Update Symfony version to 1.8 LTS until Nov. 2018 (PR [#117](https://github.com/elkarbackup/elkarbackup/pull/117))~~
* ~~Tahoe storage support~~
* ~~Client clonation feature~~
* Update DB schema
 * ~~User preferences stored in the DB: language, log lines, help tab hidden, etc~~
 * ~~Client configuration (Advanced), new fields: SSH args~~
 * ~~Limited users (they can admin only some clients [#32](../issues/32))~~
 * General preferences (Parameters) stored in the DB: show background, mail from, etc
* ~~Static menu items (no drop down): Jobs, Policies, Scripts~~
* ~~Main window: drop down button for actions [#76](../issues/76)~~
* ~~Grey buttons~~
* Hideable help panel
* Not sure: Real-time job and log status (with Socket.io?)

## 1.1.x
* Scripts
 * ~~New environment variables~~
* UI improvements
 * ~~Main window: add new Run Now button~~
 * ~~Client and job edition: improve script selector~~
 * ~~Client and job edition: remove multiple job edition~~
 * ~~Policies: improve error messages~~
 * ~~Support for custom SSH args (custom port)~~