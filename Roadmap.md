# 2.x Ideas

- [ ] Log rotation
- [ ] Amazon S3 Storage engine
- [X] Zip Storage engine
- [ ] SQLite database engine
- [ ] Multiple Email Engines. E.g MailGun, refactor to use Socket
- [ ] Soft Delete Concern
- [X] Exception generator
- [ ] Fixture Generator (solo)
- [X] Query Object - For complex queries to reduce repo bloat
- [ ] OAuth 2 authentication for mailboxes

# 3.x Ideas (Dec 2020 - March 2021)

- Minimum PHP 7.4 support (if it ships with ubuntu 20)
- Typed properties
- Preloading
- OnError/OnSuccess refactor to register as callbacks
- Service Object Result - redesign maybe. errors() and success() method to check for data or error as per Google Json style guide. This also means changing how data is stored currently first level keys. 
- Model/Cacheable - The new calculate method was added, need to investigate if find counter should be adjusted to use this. Currently not done this to prevent breaking changes.
- think of docker container using MySQL


## Investigate
- To create a standalone console application, you would include the full framework which includes things like http, which is not needed and you would need to setup a paths.php and bootstrap for this to work.