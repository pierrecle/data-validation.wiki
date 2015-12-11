`Rules` are classes registred in `RulesCollection`.

## Create a rule

### Typescript

Add the [description file](https://github.com/pierrecle/stuff-validation/tree/master/dist/stuff-validation.d.ts) in your typings directory.
Then, create a class which the abstract class [`stuffValidation.Rule`](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rule.ts):

```typescript
/// <reference path="stuff-validation.d.ts" />
class CustomRule extends stuffValidation.Rule {
  isValueValid(value:any):boolean {
    return value === 42;
  }
  
  getErrorMessage():string {
    return "The value is not 42.";
  }
}
```

### Javascript

Just create a class, shaped like the one upper:

```javascript
class CustomRule  {
  isValueValid(value) {
    return value === 42;
  }
  
  getErrorMessage() {
    return "The value is not 42.";
  }
}
```

## Register a rule

To access your rule by a string in your code, you have to register it in the [`RulesCollection`](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rule.ts):

```javascript
var sv = require('stuff-validation');
var validator = new sv.Validator();

sv.RulesCollection.addRule('customRule', new CustomRule());

// Now you can use it
validator.isValueValid(0, ['customRule']);
```

But it's not required, you can also do something like that:

```javascript
validator.isValueValid(0, [new CustomRule()]);
// Or
validator.isValueValid(0, [new ValidationRule(new CustomRule())]);
```