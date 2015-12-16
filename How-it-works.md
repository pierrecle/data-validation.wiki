As framework user, you have one entry point: the [Validator](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Validator.ts) class.

The `Validator` will validate values or object according different [ValidationRules](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/ValidationRule.ts),
whose can be parametrized and applied conditionnaly.

A `ValidationRule` uses basic [Rules](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/Rule.ts) that define the behavior of the validation itself. Those
 `Rules` can be parametrized.

Multiples `Rules` [[are given|Available-Rules]], and these rules are registred in the [RuleCollection](https://github.com/pierrecle/stuff-validation/tree/master/src/lib/RulesCollection.ts)
to have any easy access to instance of these rules. Of course you can define your own rules.

And that's nearly all :smile: