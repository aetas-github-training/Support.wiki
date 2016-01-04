## Upgrading GitHub Enterprise

:information_source: These instructions assume that you've already configured a [High Availability replica instance](https://help.github.com/enterprise/admin/guides/installation/high-availability-cluster-configuration/) and the [GitHub Enteprise backup utilities](https://github.com/github/backup-utils)

1. Connect to the GitHub Enterprise administrative shell of the _primary_ instance over SSH as the "admin" user on port 122
2. Use the `ghe-announce` command to set a scheduled maintenance banner that will be displayed to users on the GitHub Enterprise web interface, e.g.:  

  ```shell
  ghe-announce -s "GitHub Enterprise will be down for a scheduled upgrade on 2015-11-14 23:00 Eastern Time. We expect the upgrade to take no longer than 30 minutes."
  ```
3. Visit the [GitHub Enterprise Download Page](https://enterprise.github.com/releases), select the version you want to ugprade to, and copy the URL for the appropriate **upgrade** package (.pkg file) to the clipboard.
4. Download the upgrade package to the _primary_ instance using `curl`, e.g.:  
  
  ```shell
  curl -L -O https://github-enterprise.s3.amazonaws.com/ova/updates/github-enterprise-esx-2.4.0.pkg
  ```
5. Enable [maintenance mode](https://help.github.com/enterprise/admin/guides/installation/maintenance-mode/) on the _primary_ instance from the management console.
6. Wait for all active processes to complete on the GitHub Enterprise instance.
7. Take a [`backup-utils`](https://github.com/github/backup-utils) snapshot of the _primary_ instance. Note the timestamp of the backup directory.
8. Take a VM snapshot of the _primary_ instance. This VM-layer backup at this point provides an extra level of fallback should it be necessary. By taking a snapshot at this point, the restored VM would still be in maintenance mode after restoration.
9. Connect to the _replica_ instance over SSH as the "admin" user on port 122:
10. On the _replica_ instance, run `ghe-repl-stop` to stop replication.
11. On the _primary_ instance, run the `ghe-upgrade` command providing the package file name downloaded in the previous step, e.g.:
  
  ```shell
  ghe-upgrade github-enterprise-esx-2.4.0.pkg
  ```
  Follow the on-screen instructions to complete the upgrade.
12. Once the primary instance has rebooted, browse to [https://[hostname]/setup/settings](https://[hostname]/setup/settings) and click **Save settings**.
13. Remove the downtime announcement banner by SSHing into the _primary_ instance and running:

  ```shell
  ghe-announce -u
  ```
14. Disable maintenance mode on the _primary_ instance.
15. Download the upgrade package to the _replica_ instance using `curl`
16. On the _replica_ instance, run the `ghe-upgrade` command providing the package file name downloaded in the previous step.
17. After the replica instance reboots, connect to it over SSH on port 122 as the "admin" user.
18. Verify the upgrade by running:
  
  ```shell
  cat /etc/github/enterprise-release
  ```
19. On the replica instance, replication will automatically start. To ensure all replication services are running appropriately, run `ghe-repl-status`. This command will return `OK` for all services when a successful replication is in progress.

  If the command returns `Replication is not running`, the replication may still be starting. Wait about one minute before running `ghe-repl-status` again.

  If replication started correctly, the replica is successfully upgraded and you're finished. Otherwise, continue with the next steps to manually start the replication.
