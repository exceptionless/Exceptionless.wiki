We provide very reasonably priced hosting at Exceptionless. By using our hosted service, you are supporting the project and helping it get better! We also provide setup and support services.

If you would rather host Exceptionless yourself, you will need to follow the sections below.

## Setup

This section assumes that you meet the `minimum requirements` listed below and have the [latest exceptionless release artifact zip](https://github.com/exceptionless/Exceptionless/releases) downloaded and extracted to `c:\exceptionless`. 

### Testing
Please follow this section if you wish to test Exceptionless locally. This setup should **NOT** be used in production environments.

1. Please ensure that an PowerShell execution policy has been set.
  1. Open command prompt as an administrator.
  2. Enter [`powershell Set-ExecutionPolicy Unrestricted`](https://technet.microsoft.com/en-us/library/Ee176961.aspx)) and press enter.
2. Double click on `c:\exceptionless\1.LaunchExceptionless.bat`. This will automatically launch ElasticSearch, IIS Express, and your default browser to the exceptionless website.

### Production 
Please follow this section to set up Exceptionless in a production environment.
  1. Setup `Elasticsearch` ([Linux](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html), [Windows](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service-win.html)) with our [`elasticsearch.yml`](https://github.com/exceptionless/Exceptionless/blob/master/Libraries/elasticsearch.yml) config.
  2. Setup IIS (Enable `ASP.NET 4.5` and `Static Content` features) and add a new website (`c:\exceptionless\wwwroot`).
  3. Update the `Web.config` file
    1. `ElasticSearchConnectionString` should to point to your `Elasticsearch` servers.
    2. `BaseURL` should be set to the external url of the website. If you are not following the clean urls optional section below, please make sure you also add the hashbang (`/#`) to the base url.
    3. `EnableSSL` should be set to true if you have SSL certificate installed (recommended).
    4. `WebsiteMode` should be set to `Production`.
    5. Please take a quick look at the config and set any other settings to your liking (e.g., mail settings).
  4. Update the `app.config.*.js` file
    1. `BASE_URL` should be set to the external url of the website.
    2. `USE_SSL` should be set to true if you have SSL certificate installed (recommended).
  5. [Configure your clients](https://github.com/exceptionless/Exceptionless.Net/wiki/Configuration#self-hosted-options) to send errors to your website.

#### Optional

##### Redis
We recommend that you install and configure redis as it allows your app to work across multiple instances and state won't be lost when your app restarts.

  1. Setup `Redis` servers  ([Linux](http://redis.io/download), [Windows](https://github.com/MSOpenTech/redis)). 
  2. Update the RedisConnectionString in the `Web.config` file to point to your `Redis` servers.

##### Clean urls
You can enable clean urls (e.g., remove the hashbang `#!`) by following the steps below.
  1. Update the `Web.config` file 
    1. Uncomment the `rewrite` node at the bottom of the `system.webServer` section.
    2. Remove the `/#` from the end of the `BaseURL` setting.
  2. Set `USE_HTML5_MODE` to `true` in the `app.config.*.js` file.

## Requirements
We **highly recommend** that you run ElasticSearch with at least a three node setup with two master nodes on Linux. We've found the Windows versions aren't as performant or reliable as the Linux versions.

* <a href="https://msdn.microsoft.com/en-us/library/8z6watww(v=vs.110).aspx" target="_blank">.NET 4.5.1</a>
* IIS 8+ (Production) / [IIS Express 8+](https://www.microsoft.com/en-us/download/details.aspx?id=34679) (Testing)
* <a href="https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html" target="_blank">ElasticSearch 1.7.0+</a>

### Optional
We **highly recommend** that you run Redis on Linux. The Windows version is an unofficial port. We've also found the Windows version to be not as reliable or performant.

* Redis 2.8+
* IIS Rewrite
* Powershell

## Upgrading
**Please ensure that you have backed up your installation of Exceptionless before upgrading!** 

After you've followed the Setup section above to upgrade to the latest version of Exceptionless. You'll need to to run the following jobs to migrate data from previous major versions of Exceptionless. Todo this run the following jobs from the `c:\exceptionless\wwwroot\App_Data\JobRunner` folder.

### Upgrading from v1 to v2
_Please note that upgrading from v1 to v2 requires that `Redis` is installed and configured. You should also ensure the `Job.exe.config` has been updated accordingly._
```
Job.exe -t "Exceptionless.EventMigration.StackMigrationJob, Exceptionless.EventMigration"
Job.exe -t "Exceptionless.EventMigration.QueueEventMigrationsJob, Exceptionless.EventMigration"
Job.exe -t "Exceptionless.EventMigration.EventMigrationJob, Exceptionless.EventMigration" -c
```

### Upgrading from v1 to v3
_Please note that upgrading from v1 to v2 requires that `Redis` is installed and configured. You should also ensure the `Job.exe.config` has been updated accordingly._
```
Job.exe -t "Exceptionless.EventMigration.StackMigrationJob, Exceptionless.EventMigration" -s "Exceptionless.Core.Jobs.JobBootstrapper, Exceptionless.Core"
Job.exe -t "Exceptionless.EventMigration.QueueEventMigrationsJob, Exceptionless.EventMigration" -s "Exceptionless.Core.Jobs.JobBootstrapper, Exceptionless.Core"
Job.exe -t "Exceptionless.EventMigration.EventMigrationJob, Exceptionless.EventMigration" -c -s "Exceptionless.Core.Jobs.JobBootstrapper, Exceptionless.Core"
Job.exe -t "Exceptionless.EventMigration.OrganizationMigrationJob, Exceptionless.EventMigration" -s "Exceptionless.Core.Jobs.JobBootstrapper, Exceptionless.Core"
```

### Upgrading from v2 to v3
```
Job.exe -t "Exceptionless.EventMigration.OrganizationMigrationJob, Exceptionless.EventMigration" -s "Exceptionless.Core.Jobs.JobBootstrapper, Exceptionless.Core"
```