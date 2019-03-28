WIP - This will replace the existing self hosting guide when complete

# Testing
If you would like to test Exceptionless locally, please follow this section. Note that this setup should **NOT** be used in production environments and is only for testing.
 
### Requirements
* <a href="https://www.docker.com" target="_blank">Docker 18.09.0+</a>
 
### Instructions
1. Clone this repository or download the [latest Exceptionless release artifact ZIP](https://github.com/exceptionless/Exceptionless/releases) to your machine.
2. Open your terminal in the cloned or extracted directory and run `docker-compose up`. 
3. Launch your default browser [http://localhost:5000](http://localhost:5000) to view the Exceptionless login page.

Now, you can create a local account, organization, and project (highlighted in the above video) and send errors to it to test things locally.

# Production 
Please follow this section to set up Exceptionless in a production environment.

### Requirements
* <a href="https://kubernetes.io" target="_blank">Kubernetes 1.14+</a>
* <a href="https://helm.sh" target="_blank">Helm 2.13.1+</a>

### Instructions
Please note that we recommend you use Kubernetes for running in production. However, if you do not want to use Kubernetes then please follow the configuration steps below with the test instructions above. You'll need to run `docker-compose up -d` in step #2 of the test instructions to run the services in the background.

1. Clone this repository or download the [latest Exceptionless release artifact ZIP](https://github.com/exceptionless/Exceptionless/releases) to your machine.
2. TODO...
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

#### Active Directory Authentication
To enable Active Directory authentication, set `LdapConnectionString` in the `<connectionStrings>` section of the `Web.config` to your domain's LDAP URI (e.g. `LDAP://ad.domain.com/` or `LDAP://ad.domain.com/DC=domain,DC=com` ).
Please note the following:

1. Users must still go through the registration process using their AD credentials. This allows account setup to proceed as normal. AD credentials are **not** stored.
1. Exceptionless relies on the following properties being available in AD:
    * `mail`: user's email address
    * `givenName`: user's first name
    * `sn`: user's last name
    * `sAMAccountName`: user's username

#### Enabling Slack Integrations
1. Create a Slack app for your workspace
    * __Please do not distribute your app outside of your organization.__
2. Go to the `OAuth & Permissions` feature. Add a new redirect URL. The redirect URL should be your Exceptionless base URL.
3. On the *basic info* page of your Slack App, you will need to find the Client ID and Client Secret
4. In your web.config, add the following keys to the configuration:
    ``` xml
    <add key="SlackAppId" value="Client ID here" />
    <add key="SlackAppSecret" value="Client Secret here" />
    ```
5. In your app.config.*.js file, fill out the constant for `SLACK_APPID`:
    ``` js
    .constant('SLACK_APPID', 'Client ID here')
    ```
6. If you've already loaded a page in Exceptionless, you will need to do a hard refresh for the config changes to apply.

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