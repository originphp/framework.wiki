It is getting rather confusing trying to ensure its all 100% the same, so I am going to document this to help make decisions.

- [ ] All properties should should be defined as protected or private. Default properties should be protected whilst default methods are public (ruby style)
- [ ] When property is needed outside create getter/setter
- [ ] Getters setters should use same name as property.
- [ ] If the user does not need adjust then it should be only getter, not setter.
- [ ] Naming is important, for example where I have used extract, another framework might use only. Need to keep this consistent.


## Issues

- [ ] Custom Validation rules, need to be public because they are called from outside the model. How to deal with this? For user to test, it needs to public as well.