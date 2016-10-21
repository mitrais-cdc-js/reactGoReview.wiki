**[October 18, 2016]**

The sample demo work fine even it is simple one, however there are some issue found when try this framework:
## 1. ESLint Errors
There is a lot errors when run `npm run lint`. Output:
 
```✖ 3040 problems (3040 errors, 0 warnings)```

Somehow, the lint result is caused by the sample code provided does not comply with a lot of rule from airbnb, like linebreak-style, no-extraneous-dependencies, etc. 

Fix Tips:

* Remove airbnb eslint rule
* Override some rule on .eslintrc
* Fix the sample code
