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