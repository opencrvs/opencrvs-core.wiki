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