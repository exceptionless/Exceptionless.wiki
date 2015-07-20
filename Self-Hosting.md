We provide very reasonably priced hosting at Exceptionless. By using our hosted service, you are supporting the project and helping it get better! We also provide setup and support services.

If you would rather host Exceptionless yourself, you will need to follow the sections below.

## Setup

This section assumes that you meet the `minimum requirements` listed below and have the [latest exceptionless release artifact zip](https://github.com/exceptionless/Exceptionless/releases) downloaded and extracted to `c:\exceptionless`. 

### Evaluation
Please follow this section if you wish to evaluate Exceptionless locally. This setup should **NOT** be used in production environments.

1. Double click on `c:\exceptionless\1.LaunchExceptionless.bat`. This will automatically launch ElasticSearch, IIS Express, and your default browser to the exceptionless website.

### Production 
Please follow this section to set up Exceptionless in a production environment.
  1. Setup `Elasticsearch` ([Linux](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html), [Windows](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service-win.html)) with our [`elasticsearch.yml`](https://github.com/exceptionless/Exceptionless/blob/master/Libraries/elasticsearch.yml) config and `Redis `servers  ([Linux](http://redis.io/download), [Windows](https://github.com/MSOpenTech/redis)). We highly recommend that you run these on Linux systems because the Windows versions aren't as performant and reliable as the Linux versions.
  2. Setup IIS and add the Exceptionless API website ([Download](https://github.com/exceptionless/Exceptionless/releases)).
  3. Update the connection strings in the `Web.config` file to point to your `Elasticsearch` and `Redis` servers.
  4. Update the app settings (`BaseURL`, `EnableSSL`, `WebsiteMode`, etc..) in the `Web.config` file.
  5. Update the mail settings in the `Web.config` file.
  6. [Configure your clients](https://github.com/exceptionless/Exceptionless.Net/wiki/Configuration#self-hosted-options) to send errors to your install

## Requirements
* <a href="https://msdn.microsoft.com/en-us/library/8z6watww(v=vs.110).aspx" target="_blank">.NET 4.5.1</a>
* IIS 8+ (Production) / IIS Express (Evaluation)
* <a href="https://www.elastic.co/guide/en/elasticsearch/reference/1.6/setup.html" target="_blank">ElasticSearch 1.7.0+</a>
* Redis 2.8+ (Only required when load balancing, but recommended)