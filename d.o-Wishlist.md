## GitHub++

### Auto publishing of Documentation

The docs directory is automatically built and published.
* https://github.com/jsdrupal/js-client/tree/main/docs
* https://github.com/jsdrupal/js-client/blob/main/.github/workflows/publish-docs.yml
* https://github.com/jsdrupal/js-client/actions?query=workflow%3Apublish-docs
* https://jsdrupal.github.io/js-client/

### Security

#### Automated Dependency Updates
Dependabot alerts track security vulnerabilities that apply to your repository’s dependencies. As alerts are created, they appear [here](https://github.com/jsdrupal/js-client/network/alerts) and Pull Requests are automatically created.
![Screenshot of a Dependabot update](https://dependabot.com/static/eb991d2434b1b73d4e71145f50359ada/6e898/screenshot.png)

#### Code Scanning Alerts
* CodeQL Analysis https://github.com/jsdrupal/js-client/security/code-scanning
* Other options https://github.com/jsdrupal/js-client/security/code-scanning/setup

### Project Management
* Kanban boards https://github.com/jsdrupal/js-client/projects
* Milestones 
* Issue and User moderation
  * https://docs.github.com/en/free-pro-team@latest/github/building-a-strong-community/moderating-comments-and-conversations
  * https://docs.github.com/en/free-pro-team@latest/github/building-a-strong-community/managing-reported-content-in-your-organizations-repository
  * https://docs.github.com/en/free-pro-team@latest/github/building-a-strong-community/maintaining-your-safety-on-github
* Wiki (you're here!)
* Easy to use issue commenting e.g. image uploads
* Code owners for delegation https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/about-code-owners

### Development & Workflow
* Web IDE https://docs.github.com/en/free-pro-team@latest/github/developing-online-with-codespaces/about-codespaces
* Run workflows and build steps on tags/releases
* Encrypted secret management for repositories/CI

#### Publishing to npm
When a release is created of the format v[Semantic version], a GitHub action triggers which publishes to npm. Look on the right hand side of https://github.com/jsdrupal/js-client to see the latest release.

* https://github.com/jsdrupal/js-client/blob/main/.github/workflows/publish-npm.yml
* https://github.com/jsdrupal/js-client/releases
* https://github.com/orgs/jsdrupal/packages?repo_name=js-client

#### Code annotations
This is really confusing on d.o currently e.g. https://www.drupal.org/project/drupal/issues/3167034
GitHub can also provide automated annotations - https://github.com/jsdrupal/js-client/pull/2/files

## GitHub--
* Confidential issues (GitHub only has the ability to provide a security policy)
* Don't own our comment data