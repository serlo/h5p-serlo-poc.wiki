# Situation

The Serlo Editor is currently tightly coupled to serlo.org. Content created on serlo.org can only be shown there and there is no way to download, store or edit content besides our website.

# Goals

* Serlo Content can be created directly in your LMS.
* You can share content between different websites.
* You can download content to your computer.

# Approach

h5p is a platform for html5 files to allow easy creation and reuse of interactive content. Content is stored in a `.h5p` file. This file contains all dependencies to display the content (content itself, images, scripts, css ...). You can upload the file to any h5p host and display and edit it there. Some hosts include:

* Drupal (official plugin)
* Moodle (official plugin)
* Some other LMS (canbas, blackboard, ...)
* [Lumi Cloud](https://app.lumi.education/) (inofficial nodejs host)
* Lumi Desktop (inofficial electron app)

# Proof of concept