### General

- Name files with the same convention variables are named in Javascript [(Naming conventions)](https://github.com/airbnb/javascript#naming-conventions)

### Reducers

Refer directly to api methods from reducers calling `Cmd.*` methods. Calling action creators that then again call api clients creates indirection and makes the code harder to follow.

```js
// bad    👇
Cmd.run(actions.submitStepOne, {
  successActionCreator: actions.submitStepOneSuccess,
  failActionCreator: actions.submitStepOneFailed,
  args: [action.payload]
})
```

```js
// good    👇
Cmd.run(authApi.submitStepOne, {
  successActionCreator: actions.submitStepOneSuccess,
  failActionCreator: actions.submitStepOneFailed,
  args: [action.payload]
})
```

### Testing
No need for should in `it('should do something'`. You just end up repeating it in every test case and the assumption always it that it should work. Use `it('does something'` instead. As a nice bonus, you'll get a human readable list of the app's functionality as a test output.

### Coverage

Try not to ignore lines / files. If you truly have to, document the reason next to the comment