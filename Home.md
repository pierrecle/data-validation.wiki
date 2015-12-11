[stuff-validation](https://github.com/pierrecle/stuff-validation) is a node module that allows you to validate data according to rules.

In your project, you may have model objects that you want to validate, before store them in database for example. Moreover, the validation rules are nearly always 
 the same, if you can parametrize them. Why should we redevelop such painkiller features? Data validation exists from years in other frameworks
such as .Net from Microsoft, which allows you to validate your models with only some attributes. But nothing like this in Node. So, why not create such library
and maybe port them to other Javascript frameworks? That's the main purpose of [stuff-validation](https://github.com/pierrecle/stuff-validation).

So, now you know the "why", let's see the "how" here, on the [[documentation|Documentation]] page, or if you like in the source code directly.

## Dev notes

### How to run tests?

`npm test` or `gulp tsd typescript test`

### TDD?

Run in a console: `gulp watch` or if your IDE transpiles Typescript files automatically, just run `gulp watch:tests`.

Alternatively, you can use any other way to run tests in you IDE.