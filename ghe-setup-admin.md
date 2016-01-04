## GitHub Enterprise Setup & Administration

#### Installation & Setup
- [Installing GHE on AWS guide](https://help.github.com/enterprise/2.4/admin/guides/installation/installing-github-enterprise-on-aws/)
- [vCPU, Memory, Attached Storage, and Root Storage requirements](https://help.github.com/enterprise/2.4/admin/guides/installation/installing-github-enterprise-on-aws/#hardware)
- Your GitHub Enterprise license is available from https://enterprise.github.com/download
- SSH access to the appliance:
  - [Generating SSH keys](https://help.github.com/enterprise/user/articles/generating-ssh-keys/)
  - [Administrative Shell (SSH) Access](https://help.github.com/enterprise/admin/guides/installation/administrative-shell-ssh-access/)
  - For an easier alternative to Windows GUI SSH clients, consider installing [GitHub Desktop for Windows](https://desktop.github.com/). GitHub for Windows includes Git Shell (powered by [posh-git](http://dahlbyk.github.io/posh-git/)), which provides command-line tools such as `ssh-keygen`, and `ssh`.
  - When SSHed into the appliance, consider using [Screen](http://www.gnu.org/software/screen/manual/screen.html) to maintain sessions even if a connection is dropped.
- [Configuring email for notifications](https://help.github.com/enterprise/admin/guides/user-management/configuring-email-for-notifications/)
- [Hostname & subdomain isolation](https://help.github.com/enterprise/admin/guides/installation/dns-hostname-subdomain-isolation-and-ssl/)
  - :warning: We recommend not enabling GitHub Pages unless subdomain isolation is enabled.
  - :information_source: To support subdomain isolation, consider using an SSL certificate with a wildcard for `*.github.example.com` + [Subject Alternative Name (SAN)](https://en.wikipedia.org/wiki/SubjectAltName) of `github.example.com`
- [Enabling SSL](https://help.github.com/enterprise/admin/guides/installation/dns-hostname-subdomain-isolation-and-ssl/)

#### High Availability Replica Instance
- :warning: We *strongly* recommended you configure a High Availability replica instance to allow for seamless manual failover in the event of a system failure.
- [High Availability Cluster Configuration](https://help.github.com/enterprise/admin/guides/installation/high-availability-cluster-configuration/)
- [Initiating a failover to your replica instance](https://help.github.com/enterprise/admin/guides/installation/high-availability-cluster-configuration/#initiating-a-failover-to-your-replica-instance)
- [DNS failover](https://help.github.com/enterprise/admin/guides/installation/high-availability-cluster-configuration/#dns-failover)

#### Backup Utilties
- :warning: We *highly* recommend you configure automated backups using the GitHub Backup Utilities as they provide versioned snapshots for disaster recovery. GitHub Backup Utilities should be used in conjunction with the High Availability replica and your VM hypervisor's snapshot functionality.
- [Backups and disaster recovery guide](https://help.github.com/enterprise/admin/guides/installation/backups-and-disaster-recovery/)
- [GitHub open source `backup-utils`](https://github.com/github/backup-utils)
- [Getting started](https://github.com/github/backup-utils#getting-started)
- :warning: Make sure to use [`ssh-agent`](http://www.unixwiz.net/techtips/ssh-agent-forwarding.html) (preferred) or a passphrase-less key when configuring the backup host.
- [Requirements](https://github.com/github/backup-utils#requirements)
- [Scheduling backups](https://github.com/github/backup-utils#scheduling-backups)
- [Using the backup and restore commands](https://github.com/github/backup-utils#using-the-backup-and-restore-commands)
- An instance must be placed into [maintenance mode](https://help.github.com/enterprise/admin/guides/installation/maintenance-mode/) to restore from a backup snapshot
- Be sure to keep `backup-utils` up-to-date (see [Releases page](https://github.com/github/backup-utils/releases) for updates)
  - If you installed `backup-utils` using Git (e.g.: `git clone -b stable https://github.com/github/backup-utils.git`), you can easily update by performing a `git pull` in the `backup-utils` directory.
- :tv: GitHub Training Videos:
  - [GitHub Enterprise: Administration, Backups, and High Availability](https://www.youtube.com/watch?v=qB2caUMtZR4)

#### Instance Upgrade
- :information_source: [Full HA configuration upgrade playbook below](#file-2-upgrading-ghe-md)
- [Upgrading the GitHub Enterprise Virtual Machine](https://help.github.com/enterprise/admin/guides/installation/upgrading-the-github-enterprise-virtual-machine/)
- :information_source: Single-step upgrades are supported for the current and next feature release versions (e.g.: 2.2.x to 2.4.x)
- Go directly to new release downloads (without having to log in) by visiting https://enterprise.github.com/releases

#### GHE Administration
##### Site Administrators
- [Promoting or demoting a site administrator](https://help.github.com/enterprise/admin/guides/user-management/promoting-or-demoting-a-site-administrator/)
- [Site admin dashboard guide](https://help.github.com/enterprise/admin/articles/site-admin-dashboard/)
 
##### Advanced settings
- [Crafting a force push policy](https://help.github.com/enterprise/admin/articles/blocking-force-pushes-on-your-appliance/)
- [Setting Git push limits](https://help.github.com/enterprise/admin/articles/setting-git-push-limits/)
- [Preventing Users from creating organizations](https://help.github.com/enterprise/admin/articles/preventing-users-from-creating-organizations/)
- Set `user_renaming_enabled` to `false` in the global scope Site Admin Advanced Settings to prevent users from changing their usernames


##### Auditing & Monitoring
- [Auditing users across your instance](https://help.github.com/enterprise/admin/guides/user-management/auditing-users-across-your-instance/) via Site Admin tools
- [Accessing the GitHub Enterprise audit log dashboard](https://help.github.com/enterprise/admin/guides/user-management/auditing-users-across-your-instance/#accessing-the-github-enterprise-audit-log-dashboard)
- [Searching the audit log](https://help.github.com/enterprise/admin/articles/searching-the-audit-log/)
- [Forwarding audit log events](https://help.github.com/enterprise/2.4/admin/articles/audit-logging/#support-bundles)
- [Query-available audited actions](https://help.github.com/enterprise/admin/articles/audited-actions/)
- [System Resource Monitoring and Alerting](https://help.github.com/enterprise/admin/guides/installation/system-resource-monitoring-and-alerting/)
- [Modern monitoring and alerting article](http://devops.com/2014/09/02/guide-modern-monitoring-alerting/)
  - :tv: [video demo of completed setup](https://www.youtube.com/watch?v=iVoTPD8HKkw&vq=hd720)
- :tv: GitHub Training Videos:
  - [Administration, Auditing, and Reporting with GitHub Enterprise](https://www.youtube.com/watch?v=kL2HJx3eZIM)

##### Instance Maintenance
- [Maintenance Mode](https://help.github.com/enterprise/admin/guides/installation/maintenance-mode/)
- [Maintenance Mode activation & customization via the API](https://developer.github.com/v3/enterprise/management_console/#enable-or-disable-maintenance-mode)

#### User/account administration
- [User security best practices](https://help.github.com/enterprise/admin/guides/user-management/best-practices-for-user-security/)
- [User suspension](https://help.github.com/enterprise/admin/guides/user-management/suspending-and-unsuspending-users/)
- [User (Admin) promotion & demotion](https://help.github.com/enterprise/admin/guides/user-management/promoting-or-demoting-a-site-administrator/)
- :warning: Note that when using SAML authentication, if you remove a user from your identity provider, you must also manually suspend them. Otherwise, they'll continue to be able to authenticate using access tokens or SSH keys. (https://help.github.com/enterprise/2.4/admin/guides/user-management/using-saml/#revoking-access-to-your-instance) 

##### Account impersonation
- Impersonate a user by visiting `/stafftools/<username>`
- Impersonate a user via Site Admin icon (rocket ship) when viewing a user page
- Impersonate a user via Staff Tools via `\` (backslash) keyboard shortcut
- [Impersonation is an audited action](https://help.github.com/enterprise/admin/articles/audited-actions/#site-admin-tools) and the stated reason for impersonation is logged.
  - :warning: Note that only the start of impersonation is displayed in the audit log

##### User auditing
- [Audit logging](https://help.github.com/enterprise/admin/articles/audit-logging/)
- [Audited actions](https://help.github.com/enterprise/admin/articles/audited-actions/)
- [Auditing users across an organization](https://help.github.com/enterprise/admin/guides/user-management/auditing-users-across-an-organization/)
- [Auditing users across your instance](https://help.github.com/enterprise/admin/guides/user-management/auditing-users-across-your-instance/)
- [Searching the Audit Log](https://help.github.com/enterprise/admin/articles/searching-the-audit-log/)

##### Auditing active & dormant users
  - [Managing dormant users guide](https://help.github.com/enterprise/admin/guides/user-management/managing-dormant-users/)
  - Dormant users can be viewed at `/stafftools/users/dormant`

#### Command-line

##### SSH and command-line access
- [Administrative shell access](https://help.github.com/enterprise/admin/guides/installation/administrative-shell-ssh-access/)
  - Remember to connect using port `122`

##### Command-line utilities
- [Command-line utilities guide](https://help.github.com/enterprise/admin/articles/command-line-utilities/)
- Useful commands
  - [`ghe-announce`](https://help.github.com/enterprise/admin/articles/command-line-utilities/#ghe-announce) - sets a banner at the top of every GitHub Enterprise page
  - [`ghe-maintenance`](https://help.github.com/enterprise/admin/articles/command-line-utilities/#ghe-maintenance) - put the instance into maintenance mode
  - [`ghe-user-csv`](https://help.github.com/enterprise/admin/articles/command-line-utilities/#ghe-user-csv) - dumps a list of all the users in the installation in CSV format
  - `ghe-system-info` - responds with JSON of instance health stats
  - `ghe-license-info` - responds with JSON of of the currently installed license
  - [`ghe-set-password`](https://help.github.com/enterprise/admin/articles/command-line-utilities/#ghe-set-password) - set a new password to log into the [Management Console](https://help.github.com/enterprise/admin/articles/accessing-the-management-console)
  - [`ghe-org-admin-promote`](https://help.github.com/enterprise/admin/articles/command-line-utilities/#ghe-org-admin-promote)- gives organization admin privileges (by adding to the Owners team) to all users in your installation who already have Site Admin privileges
  - Useful, but not available when LDAP sync is enabled:
    - `ghe-user-promote`
    - `ghe-user-demote`
    - `ghe-user-suspend`
    - `ghe-user-unsuspend`

#### Organizations and teams: access control

- [About improved organization permissions in GitHub Enterprise 2.4 ](https://help.github.com/enterprise/2.4/user/articles/about-improved-organization-permissions/)
- [Disabling Organization Creation](https://help.github.com/enterprise/admin/articles/preventing-users-from-creating-organizations/) advanced setting
- Organizations and teams
  - [Organizations and teams guide](https://help.github.com/enterprise/admin/guides/user-management/organizations-and-teams/)
  - [What are different access permissions](https://help.github.com/enterprise/user/articles/what-are-the-different-access-permissions/)
  - [Auditing users across an organization](https://help.github.com/enterprise/admin/guides/user-management/auditing-users-across-an-organization/)
- Team administration
  - [Manual team creation](https://help.github.com/enterprise/admin/guides/user-management/creating-teams/)
  - [LDAP Sync team creation](https://help.github.com/enterprise/admin/guides/user-management/creating-teams/#creating-teams-with-ldap-sync-enabled)
  - [Permission levels for an organization repository](https://help.github.com/enterprise/user/articles/permission-levels-for-an-organization-repository/)
- Alternative access controls
  - [Fork a repo](https://help.github.com/articles/fork-a-repo/) - this is a way to enable contributions by users with read-only access
  - [What happens to forks when a repository is deleted or changes visibility?](https://help.github.com/articles/what-happens-to-forks-when-a-repository-is-deleted-or-changes-visibility/)
