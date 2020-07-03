# 3.x (draft)

Will be released by November 2020, this is released is focus on upgrading minimum requirements, removing old deprecations and fixing
design mistake.

## Requirements:

- PHP 7.3
- PHPUnit 9

## New Features
- Service Object Result data method
- Service Object Result success method

## Breaking Changes
- onError event, this is now used to register a callback
- onSuccess event, this is now used to register a callback
- afterPerform callback, this now is run even if email bounces
- `View::element()` has been replaced with `View::renderShared()`, and folder has been moved.
- `Mail::$attachments` is not longer accessible, use `Mail::attachments()` instead

## Ideas
- [ ] Soft delete behavior
- [ ] Fixture generator solo
- [ ] Seed generator
- [ ] Copy and sync between storage volumes
- [ ] Form helper between option for after label
- [ ] Option to quote column names, this was removed previously due to overhead and promoting bad practice
- [ ] Refactor Cache to use PSR friendly cache object


