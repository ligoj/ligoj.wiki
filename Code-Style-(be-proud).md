# Key points

1. Convention over code
1. CI build succeed
1. 100% code coverage for business (API container)
1. Keep high all KPIs

# Source

Always use simple words. Because long words  :
* are long to type
* increase syntax/lexical typos
* take some useless spaces in your editor and your mind
* increase the conventional naming entropy in the team

Lines length is `120` chars for code and comments.

Every technical name (variable, URL, API component) exposed to end user must be written in lower case. In addition, for non-local names (Classes, HTML identifiers, CSS classes, function) avoid using 'trimmed' nouns such as: `passwd` (`password`), `param` (`parameter`), `gen` (`generate`), `init` (`initialize`),...

Use patterns for packages or name for files of the same type as described in the bellow table.

|Type|Package convention|Name convention|
|----|----|----|
|All|	ASCII|	ASCII|
|All|JavaSript syntax|main/...|--> See Standard JS, happiness style, only on Atom and SonarQube|
|All| Java syntax|lower case package, [a-z]+ in src/main/java or src/test/java,|--> SonarQube profile enabled on your project, only on Eclipse and SonarQube|
|All| HTML syntax|main/...|--> Bootstrap Linter, only on Visual Source Code and SonarQube|
|JAX-RS| resources|...resource....|...Resource.java, use nouns, camel case|
|Spring Data Repository||...repository...|...Repository.java, use nouns, camel case|
|Exception|near the using components, but not in a "exception" package|...Exception.java, camel case|
|JPA entity|...model...|Use nouns, camel case|
|JPA property| |Use nouns, camel case, plural for collections. No `List` or `Set` suffixes.|
|View Object|near the using components, but not in a "vo" package|...Vo.java, use nouns, camel case|
|Web files (js, html, css)|...module/usecase/....|simple nouns, singular, lower case. Use `-` as word separator|
|i18n keys|../nls/messages.js or ../nls/xx/messages.js|simple nouns, lower case. Use `-` as word separator|

## Java

Avoid getter/setter, use Lombok

Use full camel case for class names, no class like `PerformanceHTTP` but `PerformanceHttp`

Keep the code the most simple as possible. For sample :
* In resources, the default repository should be named "repository".
* In resources, keep standard the names for CRUD operations. For sample `deleteUser` sould be named `delete` in a resource named `UserResource`.
* Prefer HTTP method type over HTTP path : `@DELETE /user` for deletion, and not `@POST /user/delete`
* Prefer path parameters over the body when there are only one or two parameters
* Use singular (not plural) for resources. This might hurt your feeling regarding the discussions over other practices about plural vs singular of REST resources.

### About coverage

Every Java Code line must be covered. Even "getter", if not:
- Either this code is necessary, and write the associated test
- Either delete it

### Test

JUnit5 (no JUnit4) test class must refer to the test class in the JavaDoc with a link, and should contain a field named `resource` of the corresponding type.

The name of test class for `Xyz` should be named `XyzTest`, in the same package.

The name of each test function should match to the corresponding tested function.

Prefer test of resources over the repositories.

## REST

Root path of a JAX-RS resource should match with the class name and the related entity JPA . Non unique related JPA entity is accepted and name should match to main feature. Only nouns are accepted.

All JAX-RS path, query, path parameters and form parameters must be in lower case and must be nouns. Avoid if possible the composed nouns; for sample "business-hours" should be replaced by "hours" when there is only one type of hours in the parameters. However, it's possible to use a different java parameter name in this case.

Add as much as possible JSR-303 annotation on your beans (`@NotNull`, `@Size`,..) By default all parameters without annotations are `@NotNull` and all properties are `@Nullable`. Cascaded bean validation still requires `@Valid` on cascaded property.

Dont use try/catch block for technical exception handling. Use them only to handle business rule and `BusinessException` class.

## Linters (helpers)
SonarQube, ... (to complete), see the badges for the complete list.
