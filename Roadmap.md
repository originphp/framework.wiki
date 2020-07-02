# 2.x Ideas

- [X] Log rotation
- [X] Amazon S3 Storage engine
- [X] Zip Storage engine
- [X] SQLite database engine
- [ ] Multiple Email Engines. E.g MailGun, refactor to use Socket
- [ ] Soft Delete Concern
- [X] Exception generator
- [ ] Fixture Generator (solo)
- [X] Query Object - For complex queries to reduce repo bloat
- [ ] ~OAuth 2 authentication for mailboxes~ not possible with IMAP extension
- [X] Config - changed to arrays
- [X] Add instructions to install explaining about docker
- [X] Custom docker environment to maybe include PostgreSql out the box, and different ports.
- [X] DDE to include mino and Mailhog
- [ ] Copy/sync between storages
- [ ] FormHelper - between option, for after the label
- [X] Move docker folder to config folder

## Reconsider
- [ ] Option to turn back on quoting of column names in SQL queries, this was implemented previously in GIT. 
- [X] new caching of .env can be confusing when developing, using env can access app_debug, switch this in the setup so the caching only happens when debug is off.

## 3.x Changes
- Minimum PHP 7.4 support, since this is the default version with Ubuntu 20.04
- Preloading Support
- OnError/OnSuccess refactor to register as callbacks
- deprecate engine key and use className for ExampleEngine::class (lots of docs updating)
- rename pgsql engine to postgres
- Depreciate View::view and probably elements. I think renderShared() and shortcut a shared folder.

# 3.x Ideas
- Service Object Result - redesign maybe. errors() and success(), data() to return data method to check for data or error as per Google Json style guide. This also means changing how data is stored currently first level keys. 
- Model/Cacheable - The new calculate method was added, need to investigate if find counter should be adjusted to use this. Currently not done this to prevent breaking changes.
- ~think of docker container using MySQL~
- ~Logging/Caching should be converted to PSR compatible, this will allow for injecting into other packages, e.g storage. The static classes, especially Caching does not need to be changed. Logging, just have to remove argument type~. This has been implemented just bump version.
- Cache:clear command will remove .env.php (Cached version), this cannot happen before for backward compatibility
- Remove all optional `engine` and just use className, consider Even helpers, components etc. Not sure about this as sometimes this makes things easier.
- A more attractive HTTP debug error interface
- Use the composer autoloader or remove the changing of the namespace option, recent update removed this config file but left the app.namespace configuration which is redudant.
- PHP Unit upgrade

## Investigate
- To create a standalone console application, you would include the full framework which includes things like http, which is not needed and you would need to setup a paths.php and bootstrap for this to work.
- Schema, reading constraints has a different format as in migrations compared to when using schema etc)

## Issues to consider going forward
- Not quoting of fields means can't used reserved words, need to think if this essential or not, bearing in mind the added extra overhead.
- Changes to config: application.php renamed to app.php, but data is still in App.xxxx maybe using upper first case for the letter, maybe just lower it.

- The default naming conventions for indexes and foreignKeys, `idx_name` and `fk_name`
- Convert Caching to PSR