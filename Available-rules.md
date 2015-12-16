Here is the list of the available `Rules`. Remember that you can create your own :smile:.

## Rules

* [DefinedAndNotNan](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/DefinedAndNotNan.ts): check if the value is defined and not NaN. See [default test](#Default-test)
* [Required](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Required.ts): check if the value is not null, empty object, empty array, empty string. See [details about `null` value](#Null)
* [Equals](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Equals.ts): check if the value equals a reference value. Also works with `Date` objects and any objects, using the valueOf or toString functions, the comparison **is not based on objects references**.
* [GreaterThan](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/GreaterThan.ts): check if the value is greater (or equal if parametrized) than a reference. Also works with `Date` objects and any objects, using the valueOf or toString functions.
* [LowerThan](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/LowerThan.ts): check if the value is lower (or equal if parametrized) than a reference. Also works with `Date` objects and any objects, using the valueOf or toString functions.
* [Range](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Range.ts): check if the value is the given range.
* [Is](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Is.ts): check if the value is a reference value. The difference with `Equals` is with `Objects`: `Is` checks the references of the objects.
* [Pattern](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Pattern.ts): check if the value match the reference `RegExp`. It uses `toString` function of objects.
* [Length](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rules/Length.ts): check if the length of value is `greater or equal`, `lower or equal` or `equals` the given length.

**Important note:** as said before, the rules are registrer in the `RulesCollection` to easily and quickly use them, just by their name. The naming convention
taken for the rules is the name of the class, in camel case, starting with a low letter. For example, `Required` rule can be used with the string `required`, `LowerThan`
by `lowerThan` and so on.

## Default test

The `Validator` always check if the given value is not `undefined` or `NaN`. So, the rule `DefinedAndNotNan` is automatically added.
The motivation of this behavior is that `undefined` is value that should not be settable by user/developer (use `null` instead)
and `NaN` which is by definition an invalid value: a number was expected and not a number was got.

## Null

If `null` is the value to test and the rules don't contain `Required`, the value will be valid and no validation rule will be called.
The reason is that if the value is not required, `null` is valid and there is no need to do any test on an "empty value".