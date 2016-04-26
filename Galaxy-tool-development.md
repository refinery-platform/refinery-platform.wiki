Tool development workflow (from GCC2014):

1. clone tool from Github
1. upload to a local toolshed
1. install to a local Galaxy instance from the local toolshed for testing
1. upload to the test toolshed
1. install to a dev Galaxy instance for testing
1. upload to the main toolshed
1. install to a prod Galaxy instance

Notes:

* use capsules to import tools into the main toolsheds from a local toolshed
* there is support for [dependency definitions across tool sheds](https://trello.com/c/dcT7qOfc/838-toolshed-enable-dependency-definitions-across-tool-sheds) via omitting the toolshed and/or the changeset_revision attribute in dependency definition tags: `<repository name="molecule_datatypes" owner="test" />`
* note that dependencies for workflows cannot be specified across toolsheds (e.g., must use tools from the dev toolshed as dependencies for workflows in the dev toolshed)

Resources:

* [Galaxy Intergalactic Utilities Commission Standards and Best Practices](https://galaxy-iuc-standards.readthedocs.org/)
* [Hosting a Local Galaxy Tool Shed for Developing Galaxy Tools](https://wiki.galaxyproject.org/HostingALocalToolShed)
* [Planemo](http://planemo.readthedocs.org/): command-line utilities to assist in building tools for the Galaxy project ([Github](https://github.com/galaxyproject/planemo))
* [More things I done learned about Galaxy tool development](http://www.agapow.net/science/computational-biology/galaxy/more-things-i-done-learned-about-galaxy-tool-development/)
* [Galaxy toolsheds](http://www.agapow.net/science/computational-biology/galaxy/galaxy-toolsheds/)
