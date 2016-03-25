Sputnik supports Java, Groovy and Scala projects build with Maven or Gradle.
This tutorial shows how to configure and use Sputnik in a few short steps.
  * [Configure Sputnik with GitHub account](#configure-sputnik-with-github-account)
    * [Login to Sputnik with GitHub account](#login-to-sputnik-with-github-account)
    * [Authorize Sputnik to use your GitHub account](#authorize-sputnik-to-use-your-github-account)
    * [Detect GitHub repositories](#detect-github-repositories)
    * [Check projects to be analyzed](#check-projects-to-be-analyzed)
  * [Configure repository settings] (#configure repository-settings)
    * [Select static analysis tools](#select-static-analysis-tools)
    * [Generate api key](#generate-api-key)
  * [Configure CI service](#configure-ci-service)
    * [Travis-CI](#travis-ci)
    * [CircleCI](#circleci)
  * [Build Project and read Sputnik report](#build-project-and-read-sputnik-report)

### Configure Sputnik with GitHub account

#### Login to Sputnik with GitHub account
Go to http://sputnik.touk.pl to log into Sputnik with GitHub account:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_01_v2_login_with_github.png)

![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik-10.png)

#### Authorize Sputnik to use your GitHub account
Sputnik reports of code analyses in GitHub, so it needs to have an access to your GitHub account.
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_02_authorize_application.png)


#### Detect GitHub repositories
Go to http://sputnik.touk.pl/app, press Sync Repos to see list of all your GitHub repositories.
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_03_1_sync_repos.png)

#### Check projects to be analyzed
Now check all projects that you'd like to use Sputnik
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_03_2_mark_repos.png)

### Configure repository settings
#### Select static analysis tools
For a selected project you can select tools that will be applied in the code analysis:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_03_3a_project_settings.png)

#### Generate api key
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_04_create_api_key.png)

### Configure CI service
#### Travis-CI
First, make sure the projects that have been checked in Sputnik are also selected in Travis-CI:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_05_travis_repos.png)

Then configure the project so it is built when on pull request
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_06_travis_pull_request.png)

Finally take [.travis.yml](https://raw.githubusercontent.com/TouK/sputnik-test/master/.travis.yml), replace your api_key and add the file to your project root directory

#### CircleCI
Make sure the projects that have been checked in Sputnik are also selected in Circle-CI:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_07_circleci_repos.png)

Enable **Permissive building of fork pull requests** in CircleCI project settings (Tweaks --> Experimental Settings)
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_08_circleci_fork_pr_builds.png)

Add api_key environment variable in CircleCI project settings (Tweaks --> Environment Variables)
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_09_circleci_api_key.png)

Finally add [circle.yml](https://raw.githubusercontent.com/TouK/sputnik-test/master/circle.yml) to your project root directory.

Build Project and read Sputnik report
---------------------------------------
On every pull-request Sputnik initiates analyses of code that has been changed since the previous build.
Report of the analysis is available in Sputnik or in GitHub.
If any Sputnik rule - i.e. Checkstyle, PMD, FindBugs, Scalastyle, CodeNarc etc. - is violated you should expect to see comments in GitHub:
6_sputnik_rules_violated_comment.png
You will be also shown a summary of Sputnik analysis:
6_sputnik_rules_violated_summary.png
and receive email notifications.

All reports are also available in Sputnik:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_build_report.png) 

When Sputnik does not detect any further violations summary looks like this:
![alt text](https://raw.githubusercontent.com/lordOfSputnik/sputnik-test/master/readme-resources/sputnik_github_report_test_ok.png)
