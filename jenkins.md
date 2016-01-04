## Jenkins

### Building pull requests

#### Preparation
1. Ensure that the GitHub Enterprise instance can access the Jenkins instance by URL or IP
2. Create a user in GitHub Enterprise that will be dedicated to operating as Jenkins or leverage an existing user.
3. Create a personal access token for this user with `repo` and `repo:status` scopes
4. Grant the Jenkins user `admin` access to applicable repositories using teams

#### Adding/managing plugins
1. Select *Manage Jenkins* menu.
2. Click *Manage Plugins*.
3. Install the *[GitHub plugin](#PlugIns)* and the *[GitHub Pull Request Builder](#PlugIns).* This will cause the *[GitHub API Plugin](#PlugIns)* to be installed as a dependency.
  ![](http://i.imgur.com/BQM8IuF.png)
4. Ensure all three plugins are enabled and that Jenkins has restarted.

#### Configuring account
1. Select **Manage Jenkins** menu.
2. Select **Configure System** link.
3. In the **GitHub Pull Request Builder** section:
  - Add the appropriate API URL.
  - Under *Credentials*, click ![](http://i.imgur.com/y7YYHtg.png)
    - Change *kind* to Secret Text
    - Enter the personal access token for the Jenkins user into *Secret*
    - Give a description and click <kbd>Add</kbd>
  - Perform the various API tests to ensure proper connectivity
  - Change the connection description from "Anonymous connection" to something explicit such as "FooBar, Inc. GitHub Enterprise"
4. Save the Jenkins configuration

#### Setting up a job/build
1. Select **New Item**.
2. Choose a type (free-style, maven, etc.)
3. Give it a name.
4. Complete *GitHub project* with repository URL.
   ![](http://i.imgur.com/PUEOlmq.png)
5 Select *Git* from **Source Code Management** options.
  - Complete *Repository URL*.
  - Under *Credentials*, click ![](http://i.imgur.com/y7YYHtg.png)
    - Enter the username for the Jenkins user
    - Enter the Jenkins personal access token as the password  
      *<sup>We don't use the password in case Two Factor Authentication is enabled</sup>*
    - Click <kbd>Advanced</kbd>
      - Under *Refspec*, enter `+refs/pull/*:refs/remotes/origin/pr/*`  
        *<sup>This tells the job to only build pull requests</sup>*
  - Under *Branches to build*, enter `${sha1}`
6. In the **Build Triggers** section, select:
  - *GitHub Pull Request Builder*:
    - Enable *User github hooks for build triggering*.
    - Click <kbd>Advanced</kbd>
    - Select *Build every pull request automatically without asking (Dangerous!).*      
      *<sup>Don't worry! It's not really dangerous</sup>*
7. Add your build steps, then save the job.
8. This job will now automatically build for each new commit HEAD pushed to a pull request.

### Other Jenkins resources
- [Jenkins Definitive Guide](http://www.wakaleo.com/books/jenkins-the-definitive-guide)
- [Pre-tested commits with Git](http://jenkins-ci.org/content/pre-tested-commits-git)
- [Using Jenkins](https://wiki.jenkins-ci.org/display/JENKINS/Use+Jenkins)
- :tv: [Validated build promotions](https://www.youtube.com/watch?v=Gd8OfAmKkMQ)
- [Adding a certificate authority to the Java runtime](http://mikepilat.com/2011/05/adding-a-certificate-authority-to-the-java-runtime.html)
- [Configure Git to accept a certificate](http://stackoverflow.com/questions/9072376/configure-git-to-accept-a-particular-self-signed-server-certificate-for-a-partic) 
- [Janky](https://github.com/github/janky) - a continuous integration server built on top of Jenkins and [Hubot](https://hubot.github.com/)
- [GitHub's "Building a CI server" guide](https://developer.github.com/guides/building-a-ci-server/)

### Plugins relating to GitHub/Jenkins integration: <a name="PlugIns"></a>
- [Git Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
  - Only requirement for accessing repository source code
  - Uses polling for kicking off builds
- [GitHub API Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+API+Plugin)
  - Support for other plugins to use API
- [GitHub Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Github+Plugin)
  - Adds repository linking in Jenkins UI
- [GitHub Pull Request Builder Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+pull+request+builder+plugin)
  - Uses GitHub API
  - Posts comments to Pull Request
  - Controls Commit Status 