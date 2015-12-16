Here is the list of the available `Rules`. Remember that you can create your own :smile:.

## Naming convention

As said before, the rules are registrer in the `RulesCollection` to easily and quickly use them, just by their name. The naming convention
taken for the rules is the name of the class, in camel case, starting with a low letter. For example, `Required` rule can be used with the string `required`, `LowerThan`
by `lowerThan` and so on.

## Rules

### DefinedAndNotNan
* Source: [DefinedAndNotNan.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/DefinedAndNotNan.ts)
* Description: check if the value is defined and not NaN.
This rule is always checked, see [the explaination](#default-test).

### Required
* Source: [Required.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Required.ts)
* Description: check if the value is not null, empty object, empty array, empty string. See [details about `null` value](#null).
* Samples:
```javascript
var isValid = validator.isValueValid(12, ['required']) !== null;
console.log(isValid); // true
isValid = validator.isValueValid(null, ['required']) !== null;
console.log(isValid); // false
```

### Is
* Source: [Is.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Is.ts)
* Description: check if the value is a reference value. It compares references for object objects.
* Parameters: `any`
* Samples:
```javascript
var isValid = validator.isValueValid('abc', new sf.ValidationRule('is', 'abc')) !== null;
console.log(isValid); // true

isValid = validator.isValueValid(2, new sf.ValidationRule('is', 3)) !== null;
console.log(isValid); // false

var date = new Date('2015-01-01');
isValid = validator.isValueValid(date, new sf.ValidationRule('is', new Date('2015-01-01'))) !== null;
console.log(isValid); // false

isValid = validator.isValueValid(date, new sf.ValidationRule('is', date)) !== null;
console.log(isValid); // true
```

### Equals
* Source: [Equals.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Equals.ts)
* Description: check if the value equals a reference value. Also works with `Date` objects and any objects, using the valueOf or toString functions, the comparison **is not based on objects references**.
* Parameters: `any`
* Samples:
```javascript
var isValid = validator.isValueValid('abc', new sf.ValidationRule('equals', 'abc')) !== null;
console.log(isValid); // true

var date = new Date('2015-01-01');
isValid = validator.isValueValid(date, new sf.ValidationRule('equals', new Date('2015-01-01'))) !== null;
console.log(isValid); // true

var obj1 = { toString: function() { return "abc"; } }
var obj2 = { valueOf: function() { return "abc"; } }
isValid = validator.isValueValid(obj1, new sf.ValidationRule('equals', obj2)) !== null;
console.log(isValid); // true

isValid = validator.isValueValid(2, new sf.ValidationRule('equals', 3)) !== null;
console.log(isValid); // false
```

### GreaterThan
* Source: [GreaterThan.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/GreaterThan.ts)
* Description: check if the value is greater (or equal if parametrized) than a reference. Also works with `Date` objects and any objects, using the valueOf or toString functions.
* Parameters: [IArithmeticComparisonParameters](https://github.com/pierrecle/stuff-validation/blob/master/src/lib/RuleParameters/IArithmeticComparisonParameters.ts), {`reference:any`, `orEqual:?boolean`}
* Samples:
```javascript
var isValid = validator.isValueValid(2, new sf.ValidationRule('greaterThan', {reference: 1})) !== null;
console.log(isValid); // true

var isValid = validator.isValueValid(1, new sf.ValidationRule('greaterThan', {reference: 1, orEqual: true})) !== null;
console.log(isValid); // true

isValid = validator.isValueValid(new Date('2015-01-02'), new sf.ValidationRule('greaterThan', {reference: new Date('2015-01-01')})) !== null;
console.log(isValid); // true

var obj1 = { valueOf: function() { return 1; } }
var obj2 = { valueOf: function() { return 3; } }
isValid = validator.isValueValid(obj1, new sf.ValidationRule('greaterThan', obj2)) !== null;
console.log(isValid); // false
```

### LowerThan
* Source: [LowerThan.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/LowerThan.ts)
* Description: check if the value is lower (or equal if parametrized) than a reference. Also works with `Date` objects and any objects, using the valueOf or toString functions.
* Parameters: [IArithmeticComparisonParameters](https://github.com/pierrecle/stuff-validation/blob/master/src/lib/RuleParameters/IArithmeticComparisonParameters.ts), {`reference:any`, `orEqual:?boolean`}
* Samples:
```javascript
var isValid = validator.isValueValid(2, new sf.ValidationRule('lowerThan', {reference: 3})) !== null;
console.log(isValid); // true

var isValid = validator.isValueValid(1, new sf.ValidationRule('lowerThan', {reference: 1, orEqual: true})) !== null;
console.log(isValid); // true

isValid = validator.isValueValid(new Date('2015-01-02'), new sf.ValidationRule('lowerThan', {reference: new Date('2015-01-03')})) !== null;
console.log(isValid); // true

var obj1 = { valueOf: function() { return 3; } }
var obj2 = { valueOf: function() { return 2; } }
isValid = validator.isValueValid(obj1, new sf.ValidationRule('lowerThan', obj2)) !== null;
console.log(isValid); // false
```

### Range
* Source: [Range.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Range.ts)
* Description: check if the value is the given range.
* Parameters: [IRangeParameters](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/RuleParameters/IRangeParameters.ts), {`min:any`, `max:any`}
* Samples:
```javascript
var isValid = validator.isValueValid(2, new sf.ValidationRule('range', {min: 1, max: 2})) !== null;
console.log(isValid); // true

isValid = validator.isValueValid(new Date('2015-01-02'), new sf.ValidationRule('range', {min: new Date('2015-01-01'), max: new Date('2015-01-03')})) !== null;
console.log(isValid); // true

var obj1 = { valueOf: function() { return -1; } }
var obj2 = { valueOf: function() { return 0; } }
isValid = validator.isValueValid({ valueOf: function() { return 1; } }, new sf.ValidationRule('range', {min: obj1, max: obj2})) !== null;
console.log(isValid); // false
```

### Pattern
* Source: [Pattern.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Pattern.ts)
* Description: check if the value match the reference `RegExp`. It uses `toString` function of objects.
* Parameters: `RegExp`
* Samples:
```javascript
var isValid = validator.isValueValid(2, new sf.ValidationRule('pattern', /^\d+$/)) !== null;
console.log(isValid); // true

isValid = validator.isValueValid({ toString: function() { return "foo"; } }, new sf.ValidationRule('pattern', /f[o]{0,2}/)) !== null;
console.log(isValid); // true
```

### Length
* Source: [Length.ts](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Length.ts)
* Description: check if the length of value is `greater or equal`, `lower or equal` or `equals` the given length.
* Parameters: [ILengthParameters](https://github.com/pierrecle/stuff-validation/blob/master/src/lib/RuleParameters/ILengthParameters.ts), {`min?:number`, `max?:number`, `equals?:number`}
* Samples:
```javascript
var isValid = validator.isValueValid(2, new sf.ValidationRule('length', {equals: 1)) !== null;
console.log(isValid); // true

isValid = validator.isValueValid({ toString: function() { return "foo"; } }, new sf.ValidationRule('length', {min: 1, max: 4})) !== null;
console.log(isValid); // true

isValid = validator.isValueValid([1,2,3], new sf.ValidationRule('length', {min: 1, max: 4})) !== null;
console.log(isValid); // true
```

## Default test

The `Validator` always check if the given value is not `undefined` or `NaN`. So, the rule `DefinedAndNotNan` is automatically added.
The motivation of this behavior is that `undefined` is value that should not be settable by user/developer (use `null` instead)
and `NaN` which is by definition an invalid value: a number was expected and not a number was got.

## Null

If `null` is the value to test and the rules don't contain `Required`, the value will be valid and no validation rule will be called.
The reason is that if the value is not required, `null` is valid and there is no need to do any test on an "empty value".