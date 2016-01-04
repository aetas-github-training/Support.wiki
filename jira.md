## JIRA

### Setup
1. Register a Developer Application via the GitHub account that owns repos you wish to link.
  - See [JIRA instructions](https://confluence.atlassian.com/bitbucket/linking-bitbucket-cloud-and-github-accounts-to-jira-300814271.html) for details. (This link also includes full instructions for this setup procedure.)
2. Log in to JIRA, go to _Administration_ > _Add-ons_.
3. Click _Source Control > DVCS accounts_.
4. Click <kbd>Link Bitbucket or GitHub account</kbd>.
  - Behind the scenes, JIRA is registering a new app in the GitHub account's _Personal Settings > Applications > Developer applications_. This will generate a new OAuth Client ID and Client Secret.
5. Input OAuth Client ID and Client Secret. In the _Team or User Account_ field, put the name of a GitHub account that has admin privileges for the appropriate repos.
6. Approve on GitHub OAuth via <kbd>Authorize application</kbd> confirmation.

### Notes
- DVCS account associated with specific user or organization.
- JIRA DVCS connector automatically sets up Web Hooks on all repositories.
- JIRA server (internal) requires the [connector plugin](https://marketplace.atlassian.com/plugins/com.atlassian.jira.plugins.jira-bitbucket-connector-plugin/versions).

### Other Resoruces
- Understand how to [process JIRA issues](https://confluence.atlassian.com/display/AOD/Processing+JIRA+issues+with+commit+messages) with commit messages.
* :tv: [GitHub Training video on JIRA integrations](https://www.youtube.com/watch?v=SCNWWfXpCw0).
