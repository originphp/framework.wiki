# OriginPHP Roadmap
- [ ] Migration create medium text columns
- [X] Setup testing on Travis CI
- [X] CSRF form protection middleware
- [ ] Amazon S3 Storage engine
- [ ] SQL lite database engine
- [ ] Scaffolding with table creation
- [ ] Scaffolding test, fixture generation.
- [ ] Generating tests for middleware, any thing else that is not generated automatically with generate plugin
- [ ] Generating Migration Commands by detecting Name. e.g. RemoveFieldFromTableName ?
- [ ] Migration references. e.g addReference('products','user',$options) which will create user_id field. With option to create foreignKey and addIndex.
- [X] Email Library Add message method, default html, auto convert html if template not available. Due to anti-spam considerations.
- [ ] Improve Date helper
      [ ] - time ago in words e.g about 15 hours,3 minutes less than a minute ago
- [X] API Authentication
- [X] AuthComponent run isAuthorized method, pass user or null and must return true to allow.
- [ ] Model/Collection should be either Model/Results or Model/Entities
- [X] Currently some logic for generating view is in the controller, this maybe should be changed to JsonView, XmlView etc.
- [X] Refactor Html2Text

## Other ideas
- [ ] Queue multiple engines, e.g beanstalk, redis etc

## 2.0 (ideas)
Ideas for 2.x
- [ ] PHPUnit 8.x support