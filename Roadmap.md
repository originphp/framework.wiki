# OriginPHP Roadmap

- [ ] Setup testing on Travis CI
- [x] CSRF form protection middleware
- [ ] Amazon S3 Storage engine
- [ ] SQL lite database engine
- [ ] Scaffolding with table creation
- [ ] Scaffolding test, fixture generation.
- [ ] Generating tests for middleware, any thing else that is not generated automatically with generate plugin
- [ ] Migration references. e.g addReference('products','user',$options) which will create user_id field. With option to create foreignKey and addIndex.
- [X] Email Library Add message method, default html, auto convert html if template not available. Due to anti-spam considerations.
- [ ] Improve Date helper
      [ ] - time ago in words e.g about 15 hours,3 minutes less than a minute ago
- [x] API Authentication
- [x] AuthComponent run isAuthorized method, pass user or null and must return true to allow.
- [ ] Model/Collection should be either Model/Results or Model/Entities
- [ ] Logger to be refactored so that can use other Loggers. Look at DIC PSR 3
- [ ] Currently some logic for generating view is in the controller, this maybe should be changed to JsonView, XmlView etc.
- [ ] Make project typesafe
- [ ] PSR 16
- [ ] Refactor Html2Text - checking for issues with attributes etc