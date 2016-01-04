## Platform & Integrations

#### Leveraging the Platform
- Platform communication using...
  - [Issues](https://help.github.com/enterprise/user/articles/about-issues/)
    - [Closing issues via commit messages](https://help.github.com/enterprise/user/articles/closing-issues-via-commit-messages/)
  - [Pull Requests](https://help.github.com/enterprise/user/articles/using-pull-requests/)
  - [Milestones](https://help.github.com/enterprise/user/articles/associating-milestones-with-issues-and-pull-requests/)
  - @-mentions by user handles - autocompletes by username or full name
  - @-mentions by team names (`@orgname/teamname`)
- Code review
  - Pull Requests are the home for discussion about a branch
  - Comments can be made on a [line-by-line basis](https://help.github.com/enterprise/user/articles/commenting-on-the-diff-of-a-pull-request/)
  - [Unified & side-by-side comparisons](https://help.github.com/enterprise/user/articles/comparing-commits-across-time/) are available
  - Merge-ready health with [Commit Status API](https://developer.github.com/v3/repos/statuses/) - also integrates with CI tools
  - Deployment history with [Deployment Status API](https://developer.github.com/v3/repos/deployments/)
- Releases
  - [About Releases](https://help.github.com/enterprise/user/articles/about-releases/)
  - Releases are based on [Git tags](http://git-scm.com/book/en/v2/Git-Basics-Tagging)
- Markdown & documentation
  - [Markdown Basics](https://help.github.com/enterprise/user/articles/markdown-basics/)
  - [GitHub-flavored Markdown](https://help.github.com/enterprise/user/articles/github-flavored-markdown/)
  - [Mastering Markdown guide](https://guides.github.com/features/mastering-markdown/) [[PDF](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)]
  - [Writing on GitHub](https://help.github.com/enterprise/user/articles/writing-on-github/) - (checklists, auto-linked references, @-mention autocomplete, emoji)
  - [Emoji reference](http://emoji.github.com)
- Platform features
  - `README.md` - this content is automatically displayed on the home page of every repo 
    - [Relative links in READMEs](https://help.github.com/enterprise/user/articles/relative-links-in-readmes/)
    - [Section links on READMEs](https://help.github.com/enterprise/user/articles/section-links-on-readmes-and-blob-pages/)
  - [`CONTRIBUTING.md` - Setting guidelines for repository contributors](https://help.github.com/enterprise/user/articles/setting-guidelines-for-repository-contributors/)
  - Pull requests can be [reverted with one click](https://help.github.com/enterprise/user/articles/reverting-a-pull-request/) in the GitHub web interface.
- GitHub Pages
  - [What are GitHub Pages?](https://help.github.com/enterprise/user/articles/what-are-github-pages/)
  - [Creating Pages with the automatic generator](https://help.github.com/enterprise/user/articles/creating-pages-with-the-automatic-generator/)
  - [User, Organization, and Project Pages](https://help.github.com/enterprise/user/articles/user-organization-and-project-pages/)
  - [Repository metadata on GitHub Pages](https://help.github.com/enterprise/user/articles/repository-metadata-on-github-pages/)
  - [@Mentions on GitHub Pages](https://help.github.com/enterprise/user/articles/mentions-on-github-pages/)

## Platform & Tool Integrations

#### GitHub API
- [Overview and Documentation](https://developer.github.com/v3/enterprise/)
- [Example Scripts](https://github.com/github/platform-samples)

#### Webhooks
- [Webhooks overview](https://developer.github.com/webhooks/)
- [Creating Webhooks](https://developer.github.com/webhooks/creating/)
- [Configuring Your Server](https://developer.github.com/webhooks/configuring/) (Creating a sample server to receive webhook payloads with Ruby Sinatra)
- [Testing Webhooks](https://developer.github.com/webhooks/testing/)
- [Securing your Webhooks](https://developer.github.com/webhooks/securing/)
- [Hookable](https://github.com/kdaigle/hookable) is a useful tool for testing & troubleshooting Webhooks (1-click deployable to [Heroku](http://heroku.com))

#### Services (Service Hooks) - deprecated, but still available
- [Full list of available Services](https://github.com/github/github-services/tree/master/docs)

#### CI/CD integrations
- [Jenkins](jenkins)
- [Travis Enterprise](https://enterprise.travis-ci.com/) - On-prem, Docker-based continuous integration and continuous delivery platform
- [Code Climate Enterprise](https://codeclimate.com/enterprise) - On-prem code quality/automated code review

#### Project management integrations
- [JIRA](jira)

#### Tool Integrations - IDEs, desktop apps, etc.

##### Command line
- [hub](https://hub.github.com/) - a command-line wrapper for git that makes you better at GitHub

##### Eclipse
- [GitHub Eclipse](http://eclipse.github.io/) (EGit)
- [EGit Tutorial for Beginners](http://eclipsesource.com/blogs/tutorials/egit-tutorial/)
- [GitHub Mylyn Connector](http://marketplace.eclipse.org/content/github-mylyn-connector)
- :tv: GitHub Training Videos:
  - [Leveraging Eclipse and Visual Studio for Git and GitHub](https://www.youtube.com/watch?v=wHA0nzOpIzI)
  - [Integrating GitHub with Eclipse](https://www.youtube.com/watch?v=ptK9-CNms98)

##### IntelliJ
- [Using GitHub Integration](https://www.jetbrains.com/idea/help/using-github-integration.html)
- [Using Git Integration](https://www.jetbrains.com/idea/help/using-git-integration.html)

##### MS Visual Studio 2015
- [GitHub Extension for Visual Studio](https://visualstudio.github.com/)
- :tv: GitHub Training Videos:
  - [GitHub inside your Visual Studio](http://channel9.msdn.com/Series/ConnectOn-Demand/217)
  - [Leveraging Eclipse and Visual Studio for Git and GitHub](https://www.youtube.com/watch?v=wHA0nzOpIzI)

##### GitHub Desktop Apps
- [GitHub Desktop](https://desktop.github.com/)

##### Atom
- [Atom text editor](https://atom.io/) from GitHub
- [Version Control in Atom](https://atom.io/docs/v0.196.0/using-atom-version-control-in-atom)
- [Merge Conflicts Atom plugin](https://atom.io/packages/merge-conflicts)
- :tv: GitHub Training Videos:
  - [Git Integration with Vim and Atom](https://www.youtube.com/watch?v=AsKGOeonbIs)
