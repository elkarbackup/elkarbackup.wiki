## Development
- ~~Add Travis CI build checks~~ DONE ([PR #272](https://github.com/elkarbackup/elkarbackup/pull/272))
- Add some tests
- Clean up JS code
- Implement a service (with common actions) and Voters
- Support debug logs (disabled by default)

## Installation and Packaging
- Make it compatible with other database engines (Postgres, SQLite, etc)
- Make it compatible with other web servers (Nginx)
- Create DEB source package (basically to obtain automatic builds in launchpad etc)
- Create RPM package for Fedora, Centos
- Create Ubuntu Snap package
- RaspberryPi image with ResinOS
- Linux/Windows client installer and/or agent
- Modify create_admin command to accept the password as argument (nowadays is hardcoded)

## Core
- Build a RESTful API ![](https://img.shields.io/badge/status-work--in--progress-green.svg)
- Parameters, Settings and User Preferences (#236)
- Migrate to Symfony 3.4 (LTS until 2020)
- Improve main dashboard (showClients) JS code (waiting for the API)
- Websocket support: live status update, live log streaming, etc (waiting for the API) [[1](http://socketo.me/)]
- Import/Export clients or jobs (waiting for the API) (#243)
- ~~Upload de strings to a translation platform~~ DONE ([Crowdin](https://crowdin.com/project/elkarbackup))

## Login
- Support for 2FA (webauthn / U2F)

## Backups
- ~~Run multiple backups at a time (#176)~~ DONE 
- Enable different SSH keypair per client (#157)
- Backup jobs with permissions/ownership (#201)
- I+D: support [sshync](https://github.com/mateogianolio/sshync), [syncthing](https://github.com/syncthing/syncthing) or [irsync](https://imti.co/raspberry-pi-rsync-interval/) like solution instead of `rsnapshot sync` for large file volumes with high frequency
- Push-based backups using an agent in the client (which will rsync the data on-demand to .rsync?)

## Storage
- ~~Multiple backup locations (#149)~~ DONE ([PR #273](https://github.com/elkarbackup/elkarbackup/pull/273))
- Support external storages (i.e. USB disk, not always connected) to copy/export backups

## Restore
- ~~Auto-restore in the client~~ DONE (#301)

## Scripts
- Checkbox to enable/disable *sudo* in the script (disabled by default)
- Custom environment variables for scripts (only without sudo?) #196
- Option to show/add directly community scripts (from elkarbackup-scripts)
- Script idea: copy files encrypted to a custom directory
- Script idea: upload files to cloud backup services (Google Nearline, Amazon Glacier)
- Script idea: copy config from a industrial PLC
- Script idea: backup config from network devices (Cisco/Fortigate/F5) (#287)

## Users
- User account groups with specific permissions (#202)
- LDAP integration (#215)

## Logs
- Live log streaming (waiting for the API)

## Reports & Statistics
- Email alerts: test email button in settings
- HTML e-mail alerts (optional, but enabled by default)
- Export backup statistics in JSON format (ElasticSearch, InfluxDB)
- ElkarReportsBundle: health status, failed backups, storage(s) usage, files transferred, size, etc... (with InfluxDB?)
- Weekly reports by email

## Documentation
- ~~Update the installation instructions in docs.elkarbackup.org~~
- ~~Migrate docs to Sphinx / ReadTheDocs.org? [[1](http://dont-be-afraid-to-commit.readthedocs.io/en/latest/documentation.html)] | or to [Docusaurus](https://docusaurus.io/) (ie. Rookout docs)?~~
- Merge the Elkarbackup built-in documentation with the one in elkarbackup-docs?
