# Roadmap
## 3.x (draft)
Will be released in July 2020 this is release is focused on upgrading the minimum requirements, removing old deprecations and fixing
design mistake.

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
- [ ] Soft Delete Concern
- [ ] Fixture generator solo
- [ ] Seed generator
- [ ] Copy and sync between storage volumes
- [ ] Form helper between option for after label
- [ ] Option to quote column names, this was removed previously due to overhead and promoting bad practice
- [ ] Refactor Cache to use PSR friendly cache object
- [ ] Rest controller for automatically handling rest requests
- [ ] Maintenance feature
- [ ] Queue retry failed jobs
- [ ] Queue completed jobs database table

### 4.0
Expected release Q4 2021

- Minimum PHP 7.4
- Minimum PHPUnit 10.
- Preloading support
