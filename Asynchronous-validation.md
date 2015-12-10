`data-validation` is not shipped with asynchronous rules, but it doesn't mean that you can't do asynchronous validation.

## Create a rule

As shown in the chapter about [[ how to create your own rule | Create-your-own-rules ]],
you will create a rule but instead of returning a boolean, `isValueValid` has to return a `Promise`.

```javascript
class CustomAsyncRule {
  isValueValid(value) {
    return new Promise(function(resolve, reject) {
      (value === 42) ? resolve() : reject(); 
    });
  }
}
```

## Use asynchronous rules

Now you have an asynchronous rule, you have to specify to the validator that you rule is asynchronous.

### Single asynchronous value validation

For single value validation, their is a dedicated function for asynchronous rules.

```javascript
var dv = require('data-validation');
var dataValidator = new dv.Validator();

dataValidator.isValueAsyncValid(42, new CustomAsyncRule());
```

### Single value validation

As explained in the [[ basic usage | Basic-usage ]], you can use multiple rules with `validateValue`.
Because it uses [`Promise.all`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Objets_globaux/Promise/all), the validation will stop
at the first rejected promise. So, if you have synchronous and asynchronous rules and if one of the synchronous rule fails, the returned promise will directly be rejected.
Asynchronous rules are the third parameter of `validateValue`:

```javascript
var dv = require('data-validation');
var dataValidator = new dv.Validator();

dataValidator.validateValue(42, ['required'], [new CustomAsyncRule()]);
```

### Object validation

For object validation, you have to create an another object that handle asynchronous rules and give it to `validateObject` in its configuration:

```javascript
function MyModel() {
  this.value1 = 1;
  this.value2 = null;
};

function MyModelRules() {
  this.value1 = ['required', new dv.ValidationRule('greaterThan', {reference: 0}))];
  this.value2 = ['required'];
};

function MyModelAsyncRules() {
  this.value1 = [new CustomAsyncRule()];
}

dataValidator.validateObject(new MyModel(), { rules: new MyModelRules(), asyncRules: new MyModelAsyncRules() }).then(function() {
  // do your stuff with the valid value
}, function(failingValidationRule) {
  throw failingValidationRule.getErrorMessage();
});
```

## Change the promise library

By default, the promise library used is the standard Javascript Promise library.

But you can easily change it to another, such as `BlueBird`.
The library used must be an ES6 promise compliant library, with at least `Promise.all` (which should fail-first) and constructor ES6 compliant.

```javascript
var dv = require('data-validation');
var bluebird = require('bluebird');
var dataValidator = new dv.Validator();

dataValidator.setPromiseLibrary(bluebird.Promise);
```