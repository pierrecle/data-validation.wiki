As said on [the project page](https://github.com/pierrecle/data-validation), data-validation is a node module that allows you to validate data according to rules.

In your project, you may have model objects that you want to validate, before store them in database for example. Moreover, the validation rules are nearly always 
 the same, if you can parametrize them. Why should we redevelop such painkiller features? Data validation exists from years in other frameworks
such as .Net from Microsoft, which allows you to validate your models with only some attributes. But nothing like this in Node. So, why not create such library
and maybe port them to other Javascript frameworks? That's the main purpose of [data-validation](https://github.com/pierrecle-data-validation).

So, now you know the "why", let's see the "how".

## Install

Just do the classic `npm install data-validation` stuff, but if you want to contribute, great, pull requests are always appreciated ;)

## Contribute

As said just before, pull request on [develop](https://github.com/pierrecle/data-validation/tree/develop) branch.

## API

Let's dive into the project.

1. [[ How it works ]]
2. Some examples
 * [[ Basic usage ]]
 * [[ Create your own rules ]]
 * [[ Asynchronous validation ]]
3. [[ Available rules ]]