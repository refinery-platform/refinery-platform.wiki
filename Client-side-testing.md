# Run test

Suppose you SSHed into the VM or on the server.

```bash
$ cd refinery/ui
$ grunt karma
```

#### Coverage

Karma is generating a coverage report, which helps to spot untested code. The report is generated automatically when calling `grunt karma` and can be found in `refinery/ui/coverage`.

# Technologies

- Karma (Test runner)
- Jasmine (Test framework)
- Grunt (Automates tests)
- PhantomJS (Standard test browser)
- Chrome, Firefox and Safari (Extended test browsers)

# Setup

Grunt configures and executes Karma when you call `grunt karma`. To get Karma started Grunt picks up all JavaScript vendor files from `refinery/ui/config.json` and adds them to the Karma config.

**Note:** It is **_crucial_** that the order of vendor files matches the order you would load them in HTML!