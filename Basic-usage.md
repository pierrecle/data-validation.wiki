Before everyhting, require `data-validation`:

```javascript
var dv = require('data-validation');
var dataValidator = new dv.Validator();
```

You can find the list of available rules [[here|Available-rules]].

## Single synchronous value validation

### Simple rules

If you just want to validate quickly a value according rule, it's quiet easy:

```javascript
console.log(dataValidator.isValueValid(undefined)); // failed: ValidationRule with an instance of DefinedOrNotNan as rule
console.log(dataValidator.isValueValid(null)); // success: null
console.log(dataValidator.isValueValid(null, ['required'])); // failed: ValidationRule with an instance of Required as rule
```

### Need parameters?

```javascript
var validationRule = new dv.ValidationRule('greaterThan', {reference: 10, orEqual: true});
console.log(dataValidator.isValueValid(9, [validationRule])); // failed: validationRule
console.log(dataValidatorisValueValid(null, [validationRule])); // success because required rule is not set: null
```

### Need conditionnal rule application?

```javascript
var dateTest = new Date();
var dateRef = new Date('2001-01-01');
// Apply the rule if dateRef is before 01/01/2000
var validationRule = new dv.ValidationRule('lowerThan', {reference: dateRef}, function() {
  return dateRef < new Date('2000-01-01');
});

console.log(dataValidatorisValueValid(dateTest, [validationRule])); // not applied: null
dateRef.setFullYear(1999);

console.log(dataValidator.isValueValid(dateTest, [validationRule])); // failed: validationRule
dateTest.setFullYear(1994);

console.log(dataValidator.isValueValid(dateTest, [validationRule])); // success: null
```

### Need multiple rules for a value?

```javascript
var validationRule = new dv.ValidationRule('greaterThan', {reference: 10, orEqual: true});
console.log(dataValidator.isValueValid(null, ['required', validationRule])); // failed: ValidationRule with an instance of Required as rule
console.log(dataValidator.isValueValid(9, ['required', validationRule])); // failed: validationRule
```

## Single value validation

If you read about synchronous validation, it means that you can have asynchronous validation rules.
There is a [[ dedicated chapter | Asynchronous-validation ]] about that.

But we are talking about know because you may want to validate values without caring whether the rules are synchronous or not.
From now, every functions used will return promises.

So, our previous check can also be written like this:

```javascript
var validationRule = new dv.ValidationRule('greaterThan', {reference: 10, orEqual: true});
dataValidator.validateValue(null, ['required', validationRule]).then(function() {
  // do your stuff with the valid value
}, function(failingValidationRule) {
  throw failingValidationRule.getErrorMessage();
});
```

## Object validation

If want to validate multiple values of an object, you can validate values after values, or, easier, validate all you object in one step.

```javascript
function MyModel() {
  this.value1 = 1;
  this.value2 = null;
};

function MyModelRules() {
  this.value1 = ['required', new dv.ValidationRule('greaterThan', {reference: 0}))];
  this.value2 = ['required'];
};

dataValidator.validateObject(new MyModel(), { rules: new MyModelRules() }).then(function() {
  // do your stuff with the valid value
}, function(failingValidationRule) {
  throw failingValidationRule.getErrorMessage();
});
```