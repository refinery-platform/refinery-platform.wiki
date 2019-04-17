# Meta
* Code is read much more often than it is written
* If possible, always provide a source for recommendations and rules
* Specify exact version numbers for dependencies
* Delete unnecessary code (don't comment it out)
* [If implementation is hard to explain, it's probably a bad idea](https://github.com/amontalenti/elements-of-python-style#if-the-implementation-is-hard-to-explain-its-a-bad-idea). Usually you can make a hard-to-explain function easier-to-explain via "divide and conquer" -- split it into several functions.
* No [HTTP 500 (internal server) errors](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes#5xx_Server_Error) should be displayed to the users
* Don't use "fetch": standard nomenclature is "get" for code and "retrieve" for comments and log messages
* Aim for Minimum Valuable Product ([MVP](https://github.com/cloverfield-tools/prod-module-boilerplate/blob/master/docs/contributing/versions/index.md#mvp)) with each milestone:

![Minimum Valuable Product description](https://cloud.githubusercontent.com/assets/364727/8585378/4222fd84-259e-11e5-804c-33ec952ca88d.png)

# Source formatting
* use only lowercase for URLs and file system paths (to avoid HTTP 404 errors)
  * use underscores in Django URL pattern names rather than dashes (Two Scoops 1.6.2)
  * dashes in actual URLs are fine (Two Scoops 1.6.2)
* [PEP 0008](https://www.python.org/dev/peps/pep-0008/ "Style Guide for Python Code") for Python
* [The Puppet Language Style Guide](http://docs.puppetlabs.com/guides/style_guide.html)
* line length limits:
 * 79 chars for Python (as per PEP 0008)
 * 100 chars for JavaScript
 * soft limit of 100 chars for HTML/CSS
 * 140 characters for Puppet manifests
* all file types and languages
* indent with spaces, not tabs
 * 4 for Python code (as per PEP 0008)
 * 2 for everything else (JavaScript, JSON, HTML, CSS, etc.)
* naming conventions
 * [PEP 0008](https://www.python.org/dev/peps/pep-0008/#naming-conventions) for Python
 * camelCase for JavaScript and JSON
* [command line style checking tool](https://pypi.python.org/pypi/pep8)
* Hanging indentation and brackets
```python
      # preferred
          { 'mouse': 'abc'
            'dog': 'cbd' }
      # followed-by
          {
            'mouse': 'abc', 
            'dog': 'cbd'
          }
```


# Design patterns
* Follow [The Twelve-Factor App](http://12factor.net/) methods:
 1. One codebase tracked in revision control, many deploys
 2. Explicitly declare and isolate dependencies
 3. Store config in the environment
 4. Treat backing services as attached resources
 5. Strictly separate build and run stages
 6. Execute the app as one or more stateless processes
 7. Export services via port binding
 8. Scale out via the process model
 9. Maximize robustness with fast startup and graceful shutdown
 10. Keep development, staging, and production as similar as possible
 11. Treat logs as event streams
 12. Run admin/management tasks as one-off processes
* File structure (Django and JavaScript)
 * organize by feature
 * keep tests with features

# Deployment
* Puppet
 * Parametrize classes

# REST API
* URLs should include nouns, not verbs.
* Use plural nouns only for consistency (no singular nouns).
* Use HTTP verbs (GET, POST, PUT, DELETE) to operate on the collections and elements.
* You shouldn’t need to go deeper than resource/identifier/resource.
* URL v. header:
  * If it changes the logic you write to handle the response, put it in the URL.
  * If it doesn’t change the logic for each response, like OAuth info, put it in the header.
* Query params and form data field names should be snake_case
* View set names should be singular

Resources:
* [White House Web API Standards](https://github.com/WhiteHouse/api-standards)
* [What about actions that don't fit into the world of CRUD operations?](http://stackoverflow.com/a/19648997)
* [Best Practices for Designing a Pragmatic RESTful API](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api)
* [Nobody Understands REST or HTTP](http://blog.steveklabnik.com/posts/2011-07-03-nobody-understands-rest-or-http)

# Python
* [PEP 0020](https://www.python.org/dev/peps/pep-0020/) -- The Zen of Python
* [What are the “best practices” for using import in a module?](https://docs.python.org/2/faq/programming.html#what-are-the-best-practices-for-using-import-in-a-module)
* [Module imports](https://www.python.org/dev/peps/pep-0008/#imports) should be grouped in the following order with blocks separated by a single blank line:
 1. imports from [`__future__`](https://docs.python.org/2/library/__future__.html)
 1. standard library imports
 1. imports from core Django
 1. imports from third party libraries and apps
 1. imports from the apps that you created as part of your Django project
 1. explicit relative imports from the current app
* For example:
```python
from __future__ import absolute_import

from core.views import FoodMixin
from .forms import WaffleConeForm
from .models import WaffleCone
```
* Avoid using 'import *'. It can cause name collisions that are tedious to track down.
* [Why Import Structuring is Important!](https://github.com/parklab/refinery-platform/issues/771)

* Naming rules:
  * Class names: `CamelCase`, and capitalize acronyms: `HTTPWriter`, not `HttpWriter`.
  * Variable names: `lower_with_underscores`.
  * Method and function names: `lower_with_underscores`.
  * Modules: `lower_with_underscores.py`. (But, prefer names that don't need underscores!)
  * Constants: `UPPER_WITH_UNDERSCORES`.
  * Precompiled regular expressions: `name_re`.
  * Don't be afraid to [pick a slightly longer name](https://github.com/amontalenti/elements-of-python-style#readability-counts) because it's more descriptive. No one wins any points for shortening "response" to "rsp".

* Avoid using `print`. Use the `logging` module and in [Django management commands](https://docs.djangoproject.com/en/1.7/howto/custom-management-commands/) `self.stdout` and `self.stderr`.
* [Formatting strings](https://docs.python.org/2/library/stdtypes.html#str.format):
```python
"Value: {}".format(value)
```
> Note: Simple string concatenation can be favorable in some cases when readability isn't affected
* [Formatting log messages](http://reinout.vanrees.org/weblog/2015/06/05/logging-formatting.html):
```python
logger.info("%s went %s wrong", 42, 'very')
```
* Pass file objects instead of file paths (for code testability and portability). For example, use `FileStoreItem.get_file_object()` to get a file object.
* Use [`urlparse.urljoin()`](https://docs.python.org/2/library/urlparse.html#urlparse.urljoin) and [`'/'.join()`](https://docs.python.org/2/library/stdtypes.html#str.join) to construct URL paths
* Exception handling:
 * Use `except ValueError as e:` instead of `except ValueError, e:` (https://docs.python.org/2/tutorial/errors.html#handling-exceptions)
 * Do not use bare `except:` clause (https://docs.python.org/2/howto/doanddont.html#except)
 * Every HTTP request to external services in must be wrapped in a `try` block
* [Use parens (...) for continuations](https://github.com/amontalenti/elements-of-python-style#use-parens--for-continuations):
```python
# bad
from itertools import groupby, chain, \
                      izip, islice
# good
from itertools import (groupby, chain,
                       izip, islice)
```
* [Documentation strings](https://www.python.org/dev/peps/pep-0008/#documentation-strings) in Python:
  * write docstrings for all public modules, functions, classes, and methods
  * follow [PEP 0257 -- Docstring Conventions](https://www.python.org/dev/peps/pep-0257/):
    * the `"""` that ends a multiline docstring should be on a line by itself
    * for one liner docstrings, please keep the closing `"""` on the same line
* If an opening parenthesis or square bracket is at the end of a line then the closing one should be on a line by itself
* List Comprehensions:
  - List comprehensions are an elegant way to define and create lists based on existing lists.
  - It is generally more compact and faster than normal functions and loops for creating lists.
  - We should avoid writing very long list comprehensions in one line to ensure that code is user-friendly and easy to debug.
  - Every list comprehension can be rewritten in for loop, but every for loop can’t be rewritten in the form of list comprehension.


# AngularJS and JavaScript

### [AngularJS Style Guide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md)

- Use [components](https://docs.angularjs.org/guide/component) instead of directives whenever possible
- Define 1 component per file, keeps files under 400 lines of code.
- Small functions (single responsibilities), less than 75 lines of code.
- Wrap Angular components in a [Immediately Invoked Function Expression (IIFE)](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#iife)
- Ordering Dependencies (alphabetize with groups)
    - 3rd parties 
    - Custom dependencies
```
module.factory('Service', function ($rootScope, $timeout, MyCustomDependency1, MyCustomDependency2) {
  return {
    //Something
  };
});
```
- [Bindable members up top](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y033)
- [Function Declaration to Hide Implementation Details](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y034)
- Keep ctrls small and focus. Move logic into factories.
- For consistency, [use factories instead of services, since they are so similar.](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y040)
- [Factories should have single responsibilities.](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y050)
- [Manipulate DOM in a directive](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y072)
- [Manually identify dependencies](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y091)
```
/* recommended */
angular
    .module('app')
    .controller('DashboardController', DashboardController);

DashboardController.$inject = ['$location', '$routeParams', 'common', 'dataservice'];

function DashboardController($location, $routeParams, common, dataservice) {
}
```


### [Javascript](https://github.com/airbnb/javascript/)

For code documentation, use [js doc] (http://usejsdoc.org/).
 * use [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
```javascript
'use strict';
```
 * avoid global variables
 * wrap custom code into an [IIFE](https://en.wikipedia.org/wiki/Immediately-invoked_function_expression)
```javascript
(function (window, undefined) { <CODE> })(window);
```
 * In the feature directory, keep all relevant files (partials, controllers, directives, services, etc). 
 * For filenames, use hyphens for filenames. (example-file-name.js)
 * For filenames, use . notation for file types or other identifies which are not the actual name. (example-file-name.spec.js)
 * For filenames, refrain from using the .tpls.html notation instead use .html. 

# HTML/CSS
 * Separate words in ID and class names by a hyphen
 * Avoid qualifying ID and class names with type selectors
 * When quoting attributes values, use double quotation marks.

# Version control
* We follow [Vincent Driessen's branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* Smaller (more fine grained) commits are better than large ones (makes debugging and understanding changes easier)
* Commit messages should always reference issue numbers but do not close issues via commit messages
* Create pull requests to merge feature branches into `develop` branch (merge only after changes were reviewed by at least one other team member)
* Merge feature branches back into develop often (they should not exist for longer than a week or two at most)
* Keep pull requests as small as practical, ideally under 100 lines of code ([10 tips for better Pull Requests](http://blog.ploeh.dk/2015/01/15/10-tips-for-better-pull-requests/))
* Name feature branches as follows: `<your_github_username>/<feature_branch_name>`
* Provide commit message summary under 50 chars ([Writing good commit messages](https://github.com/erlang/otp/wiki/Writing-good-commit-messages))
* Do not create more than one release branch at a time

## Merging via command line:
Step 1: From your project repository, bring in the changes and test.
```shell
git fetch origin
git checkout -b <your_github_username>/<feature_branch_name> origin/<your_github_username>/<feature_branch_name>
git merge develop
```
Step 2: Merge the changes and update on GitHub.
```shell
git checkout develop
git merge --no-ff <your_github_username>/<feature_branch_name>
git push origin develop
```
Remember to delete feature, release and hotfix branches after they are merged - locally and on GitHub.

# Issues and Milestones
* The Next milestone should contain issues only temporarily (until the next dev meeting: issues should go into the backlog or the current milestone).
* New issues should never go directly into the current milestone without team approval - only into the Next or the backlog.
* Issues describing bugs or enhancements should contain the following sections: __Steps to reproduce__, __Observed results__, __Expected results__.
* Milestones are named using following this pattern: "Release major.minor.patch" where major.minor.patch is a version number like 1.2.3

# Exceptions:
* Python Exception Hierarchy: https://docs.python.org/2/library/exceptions.html#exception-hierarchy

# References
* [U.S. Digital Services Playbook](https://playbook.cio.gov/)
* [18F Guides](https://pages.18f.gov/guides/)
* [Python Code Style](http://docs.python-guide.org/en/latest/writing/style/)
* [Google Python Style Guide](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html)
* [Django Coding Style](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)
* [JavaScript Standard Style](http://standardjs.com/)
* [jQuery JavaScript Style Guide](http://contribute.jquery.org/style-guide/js/)
* [Google JavaScript Style Guide](https://google.github.io/styleguide/javascriptguide.xml)
* [AngularJS Style Guide](https://mgechev.github.io/angularjs-style-guide/)
* [Google HTM/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.xml)
* [idiomatic.js: Principles of Writing Consistent, Idiomatic JavaScript](https://github.com/rwaldron/idiomatic.js/)
* [Pragmatic.js code style guidelines](https://github.com/madrobby/pragmatic.js)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
* [Node.js Style Guide](https://github.com/felixge/node-style-guide)
* [Code Conventions for the JavaScript Programming Language](http://javascript.crockford.com/code.html)
* [Galaxy Software Development Best Practices](https://toolshed.g2.bx.psu.edu/view/scottx611x/tophat2_with_gene_annotations)
* [10 tips for better Pull Requests](http://blog.ploeh.dk/2015/01/15/10-tips-for-better-pull-requests/)
* [Keep a simple URL structure](https://support.google.com/webmasters/answer/76329) - Google webmaster guidelines
* Puppet:
 * [Style guide](http://docs.puppetlabs.com/guides/style_guide.html)
 * [Type reference](http://docs.puppetlabs.com/references/latest/type.html)
 * [CookBook](http://www.puppetcookbook.com/)
 * [Coding Practices](https://www.safaribooksonline.com/library/view/puppet-best-practices/9781491922996/ch04.html)
