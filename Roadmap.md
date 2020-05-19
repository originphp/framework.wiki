# 2.x Ideas

- [ ] Log rotation
- [X] Amazon S3 Storage engine
- [X] Zip Storage engine
- [ ] SQLite database engine
- [ ] Multiple Email Engines. E.g MailGun, refactor to use Socket
- [ ] Soft Delete Concern
- [X] Exception generator
- [ ] Fixture Generator (solo)
- [X] Query Object - For complex queries to reduce repo bloat
- [ ] OAuth 2 authentication for mailboxes
- [ ] Config - Lets say you were adding a Company.apiToken, I am having to add to .env.php and application.php which then reads the env var. This does not seem efficient.  Need a better method for this. Maybe just use config.php which loads array, and then only use env when needed.
- [ ] Add instructions to install explaining about docker
- [ ] Custom docker environment to maybe include PostgreSql out the box, and different ports.
- [ ] DDE to include mino and Mailhog

## Reconsider
- [ ] Option to turn back on quoting of column names in SQL queries, this was implemented previously in GIT. 

## 3.x Changes
- Minimum PHP 7.4 support, since this is comes by default with Ubuntu
- Preloading Support
- OnError/OnSuccess refactor to register as callbacks
- deprecate engine key and use className for ExampleEngine::class (lots of docs updating)

# 3.x Ideas
- Service Object Result - redesign maybe. errors() and success() method to check for data or error as per Google Json style guide. This also means changing how data is stored currently first level keys. 
- Model/Cacheable - The new calculate method was added, need to investigate if find counter should be adjusted to use this. Currently not done this to prevent breaking changes.
- think of docker container using MySQL
- Logging/Caching should be converted to PSR compatible, this will allow for injecting into other packages, e.g storage. The static classes, especially Caching does not need to be changed. Logging, just have to remove argument type.
- Cache:clear command will remove .env.php (Cached version), this cannot happen before for backward compatibility
- Remove all optional `engine` and just use className, consider Even helpers, components etc

## Investigate
- To create a standalone console application, you would include the full framework which includes things like http, which is not needed and you would need to setup a paths.php and bootstrap for this to work.

## Issues to consider going forward
- Validation could be easier
- Config not sure is most efficient, slight change can make this better
- Not quoting of fields means can't used reserved words, need to think if this essential or not. 