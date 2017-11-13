The Github Issue Tracker is used to track bugs, feature requests, and other issues related to the Refinery Platform codebase. Issues related to particular deployments of the platform are discussed elsewhere.

* Search for an existing issue before opening a new one
* Include as much of specific information as possible in Github issues - if you can’t reproduce the bug, you won’t be able to fix it
* Don’t close issues until the solution is verified (all tests are passing and code review is complete); let the person who created the issue close it

## Title
The title should be a concise summary of the issue and either describe a required action, an observed problem, or a question. Here are some good examples:
- _Longterm running CSS3 animated spinners cause drop of framerate._
- _redirect user to analysis tab after analysis has launched_
- _Evaluate Django REST Framework as a replacement for Tastypie_
- _How to backup Refinery?_

## Description
The description should be comprehensive and sufficient to allow another developer to understand what the issue is about. Code snippets should always use [syntax highlighting](https://help.github.com/articles/github-flavored-markdown/#syntax-highlighting). Use of [(Github Flavored) Markdown](https://help.github.com/articles/github-flavored-markdown/) is highly recommended. Related issues should be cross-referenced (using the '#XXX' syntax).

### Bugs
[How to Report Bugs Effectively](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html). A bug report should include the commit hash in which the problem was discovered as well as the following three sections: 
- __Steps to reproduce__: detailed instructions on how to reproduce the problem.
- __Observed behavior__: a description of the problem. Relevant __log messages__ and/or __screenshots__ should be included (*do not use screenshots for text*: image content is not searchable). For Macs, [GifGrabber](https://itunes.apple.com/us/app/gifgrabber/id668208984?mt=12/) is a popular software to make gifs, which can be helpful in showing observations.
- __Expected behavior__: a description of what should have happened. If the source of the problem is known or suspected this should be discussed as well.

### Features and Enhancements
Features provide new functionality that does not yet exist in the software. Enhancements improve existing functionality and can relate to both usability and system performance. For complex new features [task lists](https://help.github.com/articles/writing-on-github/#task-lists) should be provided used.

### Technical Debt
Technical debt issues describe required updates of external libraries and tools, need for code refactoring, and other maintenance issues that (ideally) have no effect on the user experience. Links to external software should be included if relevant.

### Questions
Questions typically fall into one of the following categories: votes, discussions, or requests for comments. The issue tracker is not intended for development related questions ("How do I do X?"), those should be posted in the Slack chat.
*Note:* The individual creating a "question issue" should assign the issue to themselves and close the issue once the question has been answered.

## Labels
Labels are used to organize issues and to provide an overview of the state of the codebase. They are also intended to help with the identification of _relevant_ issues during the planning meeting. Depending on the goals of the next development cycle, _relevant_ issues could be related to a particular component of Refinery (e.g. import or visualization), they could be of a particular type (e.g. bugs or technical debt) or related to a particular layer of the system (user interface, API, etc.), therefore different label "dimensions" are used to annotate issues: __type__, __layer__, and __component__. Additionally, labels can be used to assign a __severity__ to an issue or indicate the involvement of __external tools or libraries__. These modifiers are optional and used to prioritize and assign issues to developers.

We use the following 4 labels to aid in estimating the relative size of issues: `quick-fix`, `small-fix`, `medium-fix`, `large-fix`.
As far as relative sizing goes, these labels are each twice the size of their predecessor. 

[[images/labels-for-refinery-issues.png]]

## Milestone
New issues should be assigned to the _Next_ milestone to ensure that they are discussed in the next planning meeting.

## Assignment
Assignment to a developer is optional.
