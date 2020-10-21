# Roadmap
## 3.0 [Released July 17th]
This release is focused on upgrading the minimum requirements, removing old deprecations and fixing
design mistake (onError and onSuccess).

### Requirements:

- PHP 7.3
- PHPUnit 9

### New Features
- Service Object Result `data` method
- Service Object Result `success` method
- Console option value parsing now accepts space, now you can  do `bin/console command --option value`
- Mailbox added `onSuccess` callback

### Breaking Changes
- `Job` `onError` hook, this is now used to register a callback, rename and then register.
- `Job` `onSuccess` hook, this is now used to register a callback, rename and then register.
- `Mailbox` `afterProcess` hook, this now is run even if email bounces, rename to `onSuccess` for similar behavior.
- `Mailbox` `onError` hook, this is now used to register a callback, rename and then register.
- `View::element()` has been replaced with `View::renderShared()`
- `View\Element` folder has been renamed to `View\Shared`
- `Mail::$attachments` is not longer accessible, use `Mail::attachments()` instead
- Database engine `Pgsql` renamed to `Postgres`

### PHP 7.3 new features
- use `array_key_first` and `array_key_last`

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

### 4.0
Expected release July 2021

- Minimum PHP 7.4
- Minimum PHPUnit 10

### Planned Breaking Changes
- ValidatorTrait will cause breaking changes as all data is checked not just modified, for example `isUnique`
- ServiceObject dispatch change return type from `?Result` to `Result`
- Service Result to throw error if missing data or error or has both
- Model FindAll will return Collection on no results, use $collection->isEmpty instead of empty($collection) or !$collection
- Break changes in Storage 2.0, so apps created before September will need to refactored if upgrading. (note)
- Filesystem has been upgraded to 2.0