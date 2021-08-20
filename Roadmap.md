### Ideas
- [ ] Html::table for automatically generating tables
- [ ] Html::list for list
- [ ] Soft Delete Concern
- [X] Fixture generator solo
- [X] Preloading support
- [ ] Seed generator
- [ ] Copy and sync between storage volumes
- [X] Form helper option for adding after label (template)
- [ ] Option to quote column names, this was removed previously due to overhead and promoting bad practice
- [ ] Refactor Cache to use PSR friendly cache object
- [ ] Rest controller for automatically handling rest requests
- [X] Maintenance mode
- [ ] Queue retry failed jobs
- [ ] Queue completed jobs database table
- [ ] Refactor Exceptions to all use properties
- [ ] Firewall Middleware, deprecate whitelist/blacklist use block and allow
- [X] Add functionality to test Jobs added to Queue
- [X] Add functionality to test Mailers dispatched through Queue
- [ ] Refactor Validation to work through arrays so this can be reused (BC)
- [ ] ~Separate plugins from bootstrap, and move this to base application~
- [ ] Form Helper still not flexible enough when trying to work with complicated CSS, e.g Bootstrap Horizontal forms, it makes more sense to switch from templates, to just div, label and error (use function $this->controlError('foo') maybe?), then any surrounding code can be added with ease. (BC)
- [ ] Adjust Form helper, so text control so that it can work with HTML 5 input elements (if they wish) still not supported by all browsers.
- [ ] Email Transports, e.g. SendGrid etc
- [ ] Adjust IDS to use PSR Logger
- [ ] Plugin installer should not modifying config to load plugin, this is messey. Remove this feature.
- [ ] Consider a base plugin class, which can be loaded in config/plugins.php
- [ ] Consider increasing performance by only allowing loadComponent,LoadHelper etc to use class names with namespace, this will eliminate constant resolving of everything. Possible issues is similar objects, but maybe an alias key in setting?
- [ ] Publisher, subscribe method renamed to addSubscriber, its clearer. Maybe this is the direction to go in.
- [ ] Consider have an ability to work with multiple seed files, allowing users to load different seed files at different times


### 4.0
Expected release ~July 2021~ April 21 2022

- Minimum PHP 7.4 or 8.0. Need to check rhel based distributions
- Minimum PHPUnit 10?

### Planned Breaking Changes
- Type properties will be used, this will break everything, models, jobs, commands where properties are overridden. Some how to check rector.
- Console folder seems to be redundant. Currently its Console/Command, change to look in Command and generate Stuff there
- Move the core/bootstrap.php to separate folder maybe framework/config, change the app settings as well. If somebody uses core package, this should not be in there.
- ValidatorTrait will cause breaking changes as all data is checked not just modified, for example `isUnique`
- ServiceObject dispatch change return type from `?Result` to `Result`
- Service Result to throw error if missing data or error or has both
- Model FindAll will return Collection on no results, use $collection->isEmpty instead of empty($collection) or !$collection
- Break changes in Storage 2.0, so apps created before September will need to refactored if upgrading. (note)
- Filesystem has been upgraded to 2.0
- Defer library clashes with Swoole, and is used alot by many packages, next version should include namespace for function to prevent this. [idea]
- Redesign Request so it only works with data and use factory to create request from globals, remove setting and used typed property if they need to be overridden.
- Look at Typed properties on framework, issues with typed properties that optionally null, i think this complicates things.
- Change request query, data, params, cookies etc to return default value (pending)

### Other
- Initiate the separate packages if this is all working
- ConsoleApplication::addCommand is not consistent with addMiddleware which accepts arguments, but middleware all objects need to be loaded in memory but a command not. Something to think about
- Consistency with function naming, using lots of isX toX in places but in others no example. Number helper toPercent vs percent
- Maybe change name of Resolver to App so more functionality can be added here.
- Model finderCount & calculate count, need to look into how to not duplicate code, but calculate also triggers callbacks, so need to think how to rewrite or use.
- Command line maybe use multiple short options ,e.g -abcd

There still seems to be lack of consistently when it comes to function names, due to my initial resistance against getter setter method names setX, getX however most methods already include a verb to describe what is being done, therefore I think most functions will be renamed to allow follow this standard in the future.

I think what is important is that this is as intuitive as possible, this means need to ignore any ruby item when this is the case. For example, Validation Between is better than range.