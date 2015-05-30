### Specifications and Design
* Overview
* Related Work
* Use Cases
* Architecture Overview
    * Resource Ownership and Sharing
    * File Store
* Data
    * Import from ArrayExpress
    * Import from eXframe
* Milestones and Timeline

### Development
* [[Coding Style Guide|coding-style-guide]]
* Meetings
* [Application and Technology Leaders](https://docs.google.com/spreadsheet/ccc?key=0Akk9NINSuqHPdHkyYzl5eWxXMXFxMTZvN2lIRC1MeHc)
* Getting Started
* [GitHub Repository](http://github.com/parklab/Refinery)
    * GitHub Access
    * Git usage examples
* [Pivotal Tracker](https://www.pivotaltracker.com/projects/508009)
    * [pytracker](http://code.google.com/p/pytracker/) - Python API for Tracker? Use this for deal with bug reports from userS?
* [Balsamiq Mockups](https://parklab.mybalsamiq.com/)
* Documentation
    * [Comments](http://www.python.org/dev/peps/pep-0008/#comments) from Style Guide for Python Code
    * [Docstring Conventions](http://www.python.org/dev/peps/pep-0257/)
    * Sphinx
* Guidelines
    * [Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/)
    * [How to Report Bugs Effectively](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html)
* Django
    * Configuration
    * Celery Setup
    * Haystack Setup
        * Solr Indices
    * Logging
        * Sentry Setup
    * Django Forms
        * [Use Cases and Solutions](http://agiliq.com/blog/2010/01/doing-things-with-django-forms/)
        * Bootstrap Forms
            * [Django-Bootstrap Toolkit](https://github.com/dyve/django-bootstrap-toolkit)
            * [Django-Crispy Forms](https://github.com/maraujop/django-crispy-forms)
* Galaxy
    * Galaxy Instances
* Evaluation
    * [Load Impact](http://loadimpact.com/): test website performance
    * [Mobitest](http://www.blaze.io/mobile/) - Free Mobile Web Performance Measurement Tool
* Testing
    * [Testing Django applications](https://docs.djangoproject.com/en/dev/topics/testing/)
    * [Django Testing Docs](http://djangotesting.com/)
    * [Test-Driven Django Tutorial](http://www.tdd-django-tutorial.com/) covers unit tests as well as Selenium browser tests
    * [unittest](http://docs.python.org/library/unittest.html) - Unit testing framework
    * [A Guide to Testing in Django](http://toastdriven.com/blog/2011/apr/10/guide-to-testing-in-django/)
    * [Measuring coverage](http://djangotesting.com/en/latest/coverage.html)
    * [Selenium](http://seleniumhq.org/) is for automating web applications for testing purposes (can be used with [LiveServerTestCase](https://docs.djangoproject.com/en/dev/topics/testing/#django.test.LiveServerTestCase))
    * Testing Results:
       * Load Testing Results
        * UI Testing Results

### Communication Tools
* Mailing Lists
    * [Refinery Platform Dev](https://groups.google.com/forum/#!forum/refinery-platform-dev)
    * [Refinery Platform Git](https://groups.google.com/forum/#!forum/refinery-platform-git)
    * [Refinery Platform User](https://groups.google.com/forum/#!forum/refinery-platform-user)

### Python/Django
* Resources
    * [Django Project](http://www.djangoproject.com/)
    * [7 Python libraries you should know about](http://doda.co/7-python-libraries-you-should-know-about)
* Tips and Tricks
    * **Make sure to run syncdb management command after creating or making changes to Django models.**
    * [Django Best Practices](http://lincolnloop.com/django-best-practices)
    * [What are some Best Practices for Django Development?](http://www.quora.com/What-are-some-Best-Practices-for-Django-Development) - Quora
    * Django Custom Commands
       * Options and Arguments for Custom Commands
    * [Django cheatsheets](http://www.revsys.com/django/cheatsheet/)
    * [170+ Django Conference Videos](http://equallytrue.blogspot.com/2012/05/170-django-conference-videos.html)
    * [Sending files from Django with Authentication](http://zacharyvoase.com/2009/09/08/sendfile/)
* Tools
    * Logging
        * [Sentry](http://www.getsentry.com/)
        * [Logbook](http://packages.python.org/Logbook/)
    * [Django Debug Toolbar](http://django.me/djdt) - a configurable set of panels that display various debug information about the current request/response
    * [Graph models](http://django-extensions.readthedocs.org/en/latest/graph_models.html) - renders a graphical overview of your project or specified apps
    * [South](http://south.aeracode.org/) - intelligent schema and data migrations for Django projects
* Extensions
    * [Django Crispy Forms](https://github.com/maraujop/django-crispy-forms) - more DRY, simplifies use of Bootstrap in Django forms
    * [Django URL shortener example](http://tomforb.es/creating-a-url-shortening-service-with-django)
    * [django-bootstrap-toolkit](https://github.com/dyve/django-bootstrap-toolkit) for integration with Twitter's Bootstrap

### JavaScript, CSS, HTML5
* [LESS](http://lesscss.org/) - Dynamic Stylesheet Language
* [SASS](http://sass-lang.com/) - an extension of CSS3, adding nested rules, variables, mixins, selector inheritance, and more (a Ruby-based processor for CSS)
* [Backbone.js](http://documentcloud.github.com/backbone) - Library to organize client-side JS code
* [Bootstrap](http://twitter.github.com/bootstrap/javascript.html) - UI components and layouts (by Twitter)
    * [StyleBootstrap](http://stylebootstrap.info/) - easy Bootstrap CSS styling
    * [Bootswatch](http://bootswatch.com/) - free Boostrap styles with LESS code
    * [WrapBootstrap](https://wrapbootstrap.com/) - a marketplace for premium Bootstrap themes and templates
    * [BootBox](http://bootboxjs.com/) - custom modal dialogs based on BootStrap
    * [Example for drop-down login with Bootstrap](http://mifsud.me/adding-dropdown-login-form-bootstraps-navbar/)
* [Miso](http://misoproject.com/) - A project to create client-side JavaScript data management tools and visualization components (primarily for storytelling visualizations)
* Notifications
    * [JQuery notification plugin](http://www.erichynds.com/examples/jquery-notify/)
        * [Connecting this to Django](http://www.turnkeylinux.org/blog/django-notifications)
* Tools
    * [JSHint](http://www.jshint.com/) - Tool to detect unsafe code and potential problems (there is an Eclipse plugin, too)
    * [UglifyJS](https://github.com/mishoo/UglifyJS) - Code compressor/minimizer.
    * [RequireJS](https://github.com/jrburke/requirejs) - A tool to build modular JavaScript software.
    * [Grunt](https://github.com/cowboy/grunt) - A task-oriented JavaScript build tool for the command line.
    * [A list of online IDEs](http://ask.slashdot.org/comments.pl?sid=2934357&cid=40424669)
* Visualization
    * [D3.js](http://d3js.org/) - high-level SVG graphics library for JavaScript
        * [NVD3 Charts](http://nvd3.com/)
    * [paper.js](http://paperjs.org/) - vector graphics library on Canvas
    * [jsPlumb](http://www.jsplumb.org/) - a library to visualize workflows, etc. - very nice
* [Responsive Web Design](http://www.alistapart.com/articles/responsive-web-design/)
    * [Wikipedia article](http://en.wikipedia.org/wiki/Responsive_Web_Design)
    * [A Pragmatic Approach to Responsive Web Design](http://fluid-logic.com/presentations/pragmatic-responsive-design)
    * [Resources](http://bit.ly/J2OTKy)
    * [50 Examples and Best Practices](http://designmodo.com/responsive-design-examples/)
* [iCanPlot](http://www.icanplot.org/) - Interactive HTML5 Canvas Plotting Library
* [CSS and JavaScript Techniques](http://coding.smashingmagazine.com/2012/06/21/powerful-new-cssjavascript-techniques/)
* [Fixed Header Table jQuery plugin](http://fixedheadertable.com/)

### Design Resources
* Icons
    * [Font Awesome Bootstrap Icons](http://fortawesome.github.com/Font-Awesome) - vector-based icons to replace the default icon set
    * [The Noun Project](http://thenounproject.com/) - huge collection of icons and pictograms (not CSS ready)
* Fonts
    * [Adobe TypeKit (commercial but affordable)](http://typekit.com/)
    * [Google Web Fonts (100s of fonts for free)](http://www.google.com/fonts/)
* Images and Backgrounds
    * [Subtle Patterns](http://subtlepatterns.com/) - extensive collection of tiling backgrounds (subtle patterns!)

### WebGL
* [Learning WebGL](http://learningwebgl.com/blog) - resource blog
* [Canvas Textures for Text in WebGL](http://www.spoonofdeath.com/delph/webgltext.html) - a tutorial

### Galaxy
* Setup
    * Configuration
* Resources
    * [Project Home](http://www.galaxyproject.org/)

### ISA-TAB
* Resources
    * [Project Home](http://isatab.sourceforge.net/)
    * [Specification](http://isatab.sourceforge.net/docs/ISA-TAB_release-candidate-1_v1.0_24nov08.pdf)
    * [ISA-Tab Django E-R Diagram](https://docs.google.com/drawings/d/12JaKrMGvMnyJ_nHwjGUEgwHplEkpp_-ySy_h43qQtt4/edit)

### Web Development in General
* [Rebecca Murphey on the Front End Stack](http://rmurphey.com/blog/2012/04/12/a-baseline-for-front-end-developers) - very informative blogpost