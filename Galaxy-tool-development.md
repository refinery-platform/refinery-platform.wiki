Tool development workflow (from GCC2014):

1. create a new Github repo or clone an existing tool from Github
1. upload to a local tool shed
1. install into a local Galaxy instance from the local tool shed for development/testing
1. upload to the test tool shed
1. install into a dev Galaxy instance for testing
1. upload to the main tool shed
1. install into a prod Galaxy instance

Notes:
* use capsules to import tools into the main tool sheds from a local tool shed
* there is support for [dependency definitions across tool sheds](https://trello.com/c/dcT7qOfc/838-toolshed-enable-dependency-definitions-across-tool-sheds) via omitting the `toolshed` and/or the `changeset_revision` attribute in dependency definition tags: `<repository name="molecule_datatypes" owner="test" />` (example: [tool dependencies for tophat2](https://github.com/galaxyproject/tools-devteam/blob/master/tools/tophat2/tool_dependencies.xml))
* the dependency definition file is automatically altered to include these attributes and values at prior to it being committed to the tool shed repository in the changeset
* dependencies for workflows cannot be specified across tool sheds (e.g., must use tools from the dev tool shed as dependencies for workflows in the dev tool shed)

Resources:
* [Advanced Galaxy tool development](http://planemo.readthedocs.io/en/latest/writing_advanced.html)
* [Example of a well-developed & tested Galaxy tool](https://github.com/galaxyproject/tools-iuc/blob/master/tools/abyss/abyss-pe.xml)
* [Galaxy tool xml syntax](https://docs.galaxyproject.org/en/latest/dev/schema.html)
* [Add a Galaxy tool Tutorial](https://wiki.galaxyproject.org/Admin/Tools/AddToolTutorial)
* [Galaxy Intergalactic Utilities Commission Standards and Best Practices](https://galaxy-iuc-standards.readthedocs.org/)
* [Hosting a Local Galaxy Tool Shed for Developing Galaxy Tools](https://wiki.galaxyproject.org/HostingALocalToolShed)
* [Planemo](http://planemo.readthedocs.org/): command-line utilities to assist in building tools for the Galaxy project ([Github](https://github.com/galaxyproject/planemo))
* [More things I done learned about Galaxy tool development](http://www.agapow.net/science/computational-biology/galaxy/more-things-i-done-learned-about-galaxy-tool-development/)
* [Galaxy tool sheds](http://www.agapow.net/science/computational-biology/galaxy/galaxy-toolsheds/)
