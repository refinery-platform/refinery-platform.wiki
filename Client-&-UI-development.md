1. [AngularJS](#angularjs)
  1. [Style guide](Coding-Style-Guide#javascript)
  2. [Performance profiling](#performance-profiling)
2. [Grunt](#grunt)
  1. [Grunt watch](#grunt-watch)
  2. [Running tests in major browsers from your host machine](#running-tests-in-major-browsers-from-your-host-machine)

# AngularJS

## Performance profiling

AngularJS is known to slow down the more watchers are active. As it is not always obvious where an how many watchers are active it can be helpful to have a tool visualizing the number of watchers. [ngStats][ngstats] does exactly this and furthermore shows the time it takes for Angular to go through one digest cycle.

**Include ngStats with Chrome Snippets**
1. Open Chrome's dev tool bar

2. Go to `sources/snippets`

3. Create a new snippet called `ng-stats: module`, paste the code from `dist/ng-stats.js` from the [repo][ngstats]  and hit save (CMD + S).

4. Create another snippet called `ng-stats: run`, paste the following and hit save (CMD + S).

   ```
   var ngStats = showAngularStats({
     position: 'bottomright'
   });
   ```

5. Create a third snippet called `angular-js: dev mode`, paste the following and hit save (CMD + S).

   ```
   angular.reloadWithDebugInfo();
   ```

6. Open Refinery (http://192.168.50.50:8000) and run the snippets in the following order
   1. `angular-js: dev mode`
   2. `ng-stats: module`
   3. `ng-stats: run`

[ngstats]: https://github.com/kentcdodds/ng-stats

# Grunt
Grunt is the main task runner for Refinery's front end application. There are three general grunt tasks:

1. `grunt compile`
   Standard task to use.
2. `grunt build`
   Only used in conjunction with `grunt watch`.
3. `grunt watch`
   Useful for convenient UI development.

**grunt compile** is the main task, which does all the heavy lifting to get the front end application ready for production use. This includes copying files to the production directory, minifying and concatenating, including source map creation, as well as translating less to CSS and adding vendor prefixes. Before reporting bugs please make sure you ran this task.

**grunt build** is the smaller brother of compile. It only does as little as possible to get the front end application running. This basically means that no files are minimized and no vendor prefixes are added to CSS.

**grunt watch** is the reason for _grunt build_. This tasks is watching all source files and re-runs certain parts of _grunt build_ automatically when changes are being made and triggers a page reload.

## Grunt watch
Run `fab vm conf:gdev` on the host, then `cd ui`, run `grunt watch`, point Chrome to [192.168.50.50:8000](http://192.168.50.50:8000/) and activate the [LiveReload plugin](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei). Now every time you make a change Chrome will automatically be reload by Grunt.

**Options**:
- `--autoprefix` Explicitly turns on auto-prefixing for `grunt build` and `grunt watch`. This can be useful when visual bugs are observed, e.g. Safari <= 8 doesn't support vendor-free `translate3d`.
- `--fast` Only runs the linter on files that actually changed, making the JS-related iteration much faster.

**Note**:
- Make sure to have [Grunt's CLI installed](http://gruntjs.com/getting-started#installing-the-cli) on your host machine, which requires Node.js with NPM.
- Be sure that you start Grunt on your local file system and **not** from within the VM.

#### Why are there two separate tasks for compiling and building?
The `build` task does as little as possible that is needed to get Refinery up and running, e.g. translating `LESS` into `CSS` and copying `JS` files to their appropriate directory. These tasks is usually very fast, while computationally more challenging tasks like minimized are omitted to make `grunt watch` as responsive as possible.

## Running tests in major browsers from your host machine

Currently, unit tests are executed by [PhantomJS][phantomjs], a headless WebKit browser, on the VM. While PhantomJS is flexible solution, it might be good to evaluate tests in other browsers too. Run

```
$ grunt test --host
```

to execute unit tests on your host machine's PhantomJS, Chrome, Firefox and Safari.

[phantomjs]: http://phantomjs.org/ 