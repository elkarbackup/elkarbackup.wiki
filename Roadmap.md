# Roadmap

## 1.1.x
* Scripts
 * ~~New environment variables~~
* UI improvements
 * ~~Main window: add new Run Now button~~
 * ~~Client and job edition: improve script selector~~
 * ~~Client and job edition: remove multiple job edition~~
 * ~~Policies: improve error messages~~
 * ~~Support for custom SSH args (custom port)~~


## 1.2.x
* ~~Update Symfony version to 1.8 LTS until Nov. 2018 (PR [#117](https://github.com/elkarbackup/elkarbackup/pull/117))~~
* ~~Tahoe storage support~~
* Update DB schema
 * User preferences stored in the DB: language, log lines, help tab hidden, etc
 * General preferences (Parameters) stored in the DB: show background, mail from, etc
 * Client configuration (Advanced), new fields: SSH args, Rsync args
 * ~~Limited users (they can admin only some clients [#32](../issues/32))~~
* Update Dojo version from 1.8.1 to 1.10
 * Optional: use jQuery and Bootstrap JS instead
* Real-time job and log status (with Socket.io?)
* Main window: drop down button for actions
* Grey buttons
* Hideable help panel
* Static menu items (no drop down): Jobs, Policies, Scripts