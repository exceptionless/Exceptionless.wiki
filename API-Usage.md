## Exceptionless API Usage

Our API utilizes Swagger and Swashbuckle to automatically generate, update, and display documentation (which means it works automatically on self-hosted environments), is a great resource for our users that want to get their hands dirty and use Exceptionless data to roll their own tools, dashboards, etc.

## Index
* Setup
 * Accessing the API
 * Get Your User Scoped Token
 * Get a New Token

* Usage
 * Posting an Event
 * Get Event by Reference ID
 * Get Event via Search Filter
 * Get Organizations and Projects
 * How to Authenticate to the API
   * Bearer Authentication
    * Authenticate via Query String

***
***

## Setup
### 1. Accessing the API

To access the Exceptionless API, visit <https://api.exceptionless.io> and click on the “API Documentation” link to be taken to the API documentation.

### 2. Get Your User Scoped Token

Go to [Auth controller action](https://api.exceptionless.io/docs/index#!/Auth/Auth_Login) and enter your login credentials.

Enter JSON into the model field, or click the yellow box on the right to pre-populate the field with acceptable JSON fields. Just replace the values you want to specify and remove the fields you don’t need, like invite token.

![Get User Scope Token](Images/API/01get-user-scope-token1.png)

Click “Try it out!” and generate your token. Take note of the response messages section above the button, as it details the possible codes that would be returned in the event of an error (e.g. 401 if the user name or email address was incorrect).

![Get User Scope Token 2](Images/API/01get-user-scope-token2.png)

Take your generated token and put it in the “api_key” field at the top of the page and click “Explore.” This authorizes you via bearer authentication, authenticates you to the rest api, and allows you to call controller actions.

![Add Token](Images/API/02add-token-refresh-page.png)

### 3. Get a New Token

Now you have to get a new token for the project you want to work on and assign it a user role (scope) of “user.” We do this because we want to do more than just post events (client scoped tokens only allow you to post events), we want to retrieve them. Creating a new token also allows us to revoke the token later.

1 - Get your project ID from the Exceptionless Dashboard. It can be found in the URL of that project’s dashboard.

![Get Project](Images/API/03get-project-ID.png)

2 - Navigate to [Tokens > POST /api/v2/projects/{projectId}/tokens](https://api.exceptionless.io/docs/index#!/Token/Token_PostByProject), enter our Project ID, and set up our token to include the user scope and a quick note.

![Get New Token](Images/API/04get-new-token1.png)

3 - Click “Try it out!” and generate our new token id.

![Get New Token 2](Images/API/04get-new-token2.png)

4 - Copy this new token and place it in the “api_key” field at the top of the page and click “Explore.” Now everything you do will be authenticated to this new user token you’ve just created.

***
***

## Usage
### Posting an Event

![Post Event](Images/API/05post-event1.png)
![Post Event](Images/API/06-post-event1half.png)
![Post Event 2](Images/API/05post-event2-e1430946143322.png)


***

### Get Event by Reference ID

![Get By Reference ID](Images/API/06-get-by-reference-ID2.png)

***

### Get Event via Search Filter

![Get By Filter](Images/API/07-get-all-filter-reference.png)
![Get By Filter 2](Images/API/07-get-all-filter-reference2.png)

***

### Get Organizations and Projects

#### Organizations

![Get Organizations](Images/API/08get-organizations1.png)
![Get Organizations 2](Images/API/08get-organizations2.png)

#### Projects

![Get Projects](Images/API/09get-projects1.png)
![Get Projects 2](Images/API/09get-projects2.png)
***

### How to Authenticate to the API

#### Bearer Authentication

![Bearer Auth](Images/API/10-bearer-auth-key.png)

#### Authenticate via Query String

![Auth by Query String](Images/API/11-url-query-string-version.png)