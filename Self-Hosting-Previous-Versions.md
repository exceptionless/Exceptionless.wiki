# This document is an archive and covers self hosting the older versions of Exceptionless.

# Testing
If you would like to test Exceptionless locally, please follow this section. Note that this setup should **NOT** be used in production environments and is only for testing.
 
### Requirements
* <a href="https://msdn.microsoft.com/en-us/library/8z6watww(v=vs.110).aspx" target="_blank">.NET 4.6.1</a>
* <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html" target="_blank">Java JDK 1.8+</a>
 * The <a href="https://confluence.atlassian.com/display/DOC/Setting+the+JAVA_HOME+Variable+in+Windows" target="_blank">JAVA_HOME environment variable</a> must also be configured when using Windows.
* [IIS Express 8+](https://www.microsoft.com/en-us/download/details.aspx?id=34679)
* [PowerShell 3+](https://www.microsoft.com/en-us/download/details.aspx?id=34595)
 * Ensure a PowerShell execution policy has been set by opening a command prompt as administrator, entering [`powershell Set-ExecutionPolicy Unrestricted`](https://technet.microsoft.com/en-us/library/Ee176961.aspx), and pressing enter.
 
### Instructions
Perform the below steps or [watch this short YouTube video](http://www.youtube.com/watch?v=P01v289dR10).
 
0. Ensure **all** the above requirements are met.
0. Download the [latest Exceptionless release artifact ZIP](https://github.com/exceptionless/Exceptionless/releases) to your machine.
0. Unblock the ZIP file by right clicking, going to properties, clicking `Unblock` and then the `Apply` buttons, then extract the files.
0. Double click on `Start.bat` in the extracted folder. This will automatically launch Elasticsearch , IIS Express, and your default browser to the Exceptionless login page.
 
Now, you can create a local account, organization, and project (highlighted in the above video) and send errors to it to test things locally.

# Production 
Please follow this section to set up Exceptionless in a production environment.

### Requirements
We **highly recommend** that you run Elasticsearch with at least a three node setup with two master nodes on Linux. We've found the Windows versions aren't as performant as the Linux versions.

* <a href="https://msdn.microsoft.com/en-us/library/8z6watww(v=vs.110).aspx" target="_blank">.NET 4.7</a>
* IIS 7.5+
* <a href="https://www.elastic.co/guide/en/elasticsearch/reference/5.6/setup.html" target="_blank">**ElasticSearch 5.6**</a>.  We also have a guide located [here](https://github.com/exceptionless/Exceptionless/wiki/Elasticsearch-setup-guide).

### Instructions
0. Ensure **all** the above requirements are met.
0. Download the [latest Exceptionless release artifact ZIP](https://github.com/exceptionless/Exceptionless/releases) to your machine.
0. Unblock the ZIP file by right clicking, going to properties, clicking `Unblock` and then the `Apply` buttons, then extract the files.
0. In the extracted directory, create the `Logs` sub-directory if it does not exist. Make sure that `App_Data` and the `Logs` directory is writable by the IIS user. To do this: Right click `>` Properties `>` Tab: Security `>` Edit `>` Select `IIS_IUSRS` and check the box for `Full Control`.
0. Setup [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/setup.html). We also have a guide located [here](https://github.com/exceptionless/Exceptionless/wiki/Elasticsearch-setup-guide). 
0. Setup IIS (Enable `ASP.NET 4.6` and `Static Content` features) and add a new website pointing to the `wwwroot` folder that can be found inside of the extracted folder from step 3.
0. Update the `Web.config` file
    1. `ElasticSearchConnectionString` should to point to your Elasticsearch servers.
    1. Add the following `<appSettings>` keys to your `web.config` file. This controls how many shards and replicas each index should be created with. For a single node setup, these values should be set `1` and `0`, respectively. For the recommended Elasticsearch cluster (3 nodes, two masters) the values `3` and `1` are suggested.
    ```xml
      <add key="ElasticSearchNumberOfShards" value="..." />
      <add key="ElasticSearchNumberOfReplicas" value="..." />
    ```
    1. `BaseURL` should be set to the external url of the website. If you are not following the clean urls optional section below, please make sure you also add the hashbang (`/#!`) to the base url.
    1. `EnableSSL` should be set to true if you have SSL certificate installed (recommended). If you do not have one for your domain, you can create a self-signed one in IIS Manager by clicking on the current server in the left pane, double clicking `Server Certificates` and then clicking `Create self-signed certificate` on the right pane that appears.
    1. `WebsiteMode` should be set to `Production` if you want to send unrestricted emails.
    1. Please take a quick look at the config and set any other settings to your liking (e.g., mail settings). Any property present inside [Settings.cs](https://github.com/exceptionless/Exceptionless/blob/05467f1f35c84c43b0042fc3badeaf92802f9bc6/src/Exceptionless.Core/Settings.cs) can also be configured here.
0. Update the `app.config.*.js` file
    1. `BASE_URL` should be set to the external url of the website. This value should __NOT__ have the hashbang (`/#!`) appended even if it is appended in the server config.
    1. `USE_SSL` should be set to the same value as `EnableSSL` in the `app.config`. 
    1. __Note__: if you make changes to the config file _after_ loading a page in Exceptionless you need to do a hard refresh.
0. [Configure your clients](https://github.com/exceptionless/Exceptionless.Net/wiki/Configuration#self-hosted-options) to send errors to your website.

Now, you can create a local account, organization, and project and send errors to it.

### Optional

#### Redis
We recommend that you install and configure redis as it allows your app to work across multiple instances and state won't be lost when your app restarts. We **highly recommend** that you run Redis 3.0+ on Linux. The Windows version is an unofficial port. We've also found the Windows version to be not as reliable or performant.

1. Setup Redis 3.0+ ([Linux](http://redis.io/download), [Windows](https://github.com/MSOpenTech/redis)). 
1. Update the RedisConnectionString in the `Web.config` file to point to your Redis servers. Here is an example connection string that connects to a local Redis instance: `localhost:6379,abortConnect=false`. 

#### Clean urls
You can enable clean urls (e.g., remove the hashbang `#!`) by following the steps below. Before continuing, please ensure that you have [IIS Rewrite](http://www.iis.net/downloads/microsoft/url-rewrite) installed. 
1. Update the `Web.config` file 
    1. Uncomment the `rewrite` node at the bottom of the `system.webServer` section.
    1. Remove the `/#` from the end of the `BaseURL` setting.
    1. Comment out the `<remove name="RewriteModule" />` element under `system.webServer\modules` section.
1. Set `USE_HTML5_MODE` to `true` in the `app.config.*.js` file.

#### Active Directory Authentication
To enable Active Directory authentication, set `LdapConnectionString` in the `<connectionStrings>` section of the `Web.config` to your domain's LDAP URI (e.g. `LDAP://ad.domain.com/` or `LDAP://ad.domain.com/DC=domain,DC=com` ).
Please note the following:

1. Users must still go through the registration process using their AD credentials. This allows account setup to proceed as normal. AD credentials are **not** stored.
1. Exceptionless relies on the following properties being available in AD:
    * `mail`: user's email address
    * `givenName`: user's first name
    * `sn`: user's last name
    * `sAMAccountName`: user's username

#### Running jobs out of process
By default, all jobs run in process. If you find that your event processing is falling behind continually you can fire up and scale out multiple job instances. By running the jobs out of process you are responsible for ensuring all jobs are running or some functionality will not work.

1. Setup `Redis` by following the steps above. This allows exceptionless to communicate to the jobs that are running out of process.
1. Update the `Web.config` file and set the `RunJobsInProcess` AppSetting to `false`.
1. You'll need to update the job configuration settings. You can do this one of two ways:
    1. Use environment variables to configure exceptionless. You can do this by adding a new environment variable with `Exceptionless_{SETTING NAME}` (Example: `Exceptionless_BaseURL`, `Exceptionless_ElasticSearchConnectionString`). We recommend this approach as it's easier and works great when deploying to azure.
    1. Open the `App_Data\jobs` folder and configure each job's xxxx.exe.config with the configuration settings you have defined in your root web.config
1. Launch the jobs located in the `App_Data\jobs` folder and click the `run.bat` file to run the selected job. You can set these to run as a service or run manually.

#### Enabling Slack Integrations

1. Create a Slack app for your workspace
    * __Please do not distribute your app outside of your organization.__
1. Go to the `OAuth & Permissions` feature. Add a new redirect URL. The redirect URL should be your Exceptionless base URL.
1. On the *basic info* page of your Slack App, you will need to find the Client ID and Client Secret
1. In your web.config, add the following keys to the configuration:
    ``` xml
    <add key="SlackAppId" value="Client ID here" />
    <add key="SlackAppSecret" value="Client Secret here" />
    ```
1. In your app.config.*.js file, fill out the constant for `SLACK_APPID`:
    ``` js
    .constant('SLACK_APPID', 'Client ID here')
    ```
1. If you've already loaded a page in Exceptionless, you will need to do a hard refresh for the config changes to apply.

# Upgrading
Please see the [Upgrading](Upgrading) for details on how to upgrade to the current version.

# Troubleshooting
If you are having issues please try the following to resolve the issues. If this doesn't work please open an issue or contact us on [slack](https://slack.exceptionless.com).
* Make sure you meet all the [requirements](https://github.com/exceptionless/Exceptionless/wiki/Self-Hosting/_edit#requirements) and that all system updates and patches are installed. A note to Windows users: It also doesn't hurt to reboot after installing Windows updates to resolve any weird IIS issues.
* Make sure you are running the latest release by visiting our [releases page](https://github.com/exceptionless/Exceptionless/releases). You can verify the version you are currently running by accessing the status page [`http://localhost/api/v2/status`](http://localhost/api/v2/status).
* If you enabled [`Clean urls`](https://github.com/exceptionless/Exceptionless/wiki/Self-Hosting/_edit#clean-urls) functionality and you are getting `404`'s when refreshing the web page. It never hurts to reinstall `IIS Rewrite`
* If you are not receiving emails, please ensure you have the proper email settings defined in the `web.config`.
* You can also enable detailed logging by updating the [`nlog.config`](https://github.com/exceptionless/Exceptionless/blob/master/Source/Api/NLog.config#L32) minimum log level (`minlevel`) to `Trace`. This will help you diagnose the issues you are seeing. There are two ways to view the log information:

    1. Open the log file that will be created in the `Logs` folder.
    1. Create a new exceptionless project and then add the following [`appSettings` to the `web.config`](https://github.com/exceptionless/Exceptionless/blob/master/Source/Api/Web.config#L8). After this has been done, you can view the logs in real time via the Exceptionless dashboard. _Please note that if queue processing is not working, the only way to view the logs is step 1._
    ``` xml
    <add key="Exceptionless:ApiKey" value="API_KEY_OF_NEWLY_CREATED_PROJECT" />
    <add key="Exceptionless:ServerUrl" value="http://BASE_URL_OF_THIS_WEBSITE_WITH_PORT" />
    ```