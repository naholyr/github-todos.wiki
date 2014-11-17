**IMPORTANT** Since version `2.0.0`, all the API is promise-based.

Issue services are located in `lib/issue-service`.

### Implement a new issue service

Fork and create a new module `lib/issue-service/<your-service>`.

You should take a look at [lib/issue-service/github.js](https://github.com/naholyr/github-todos/blob/master/lib/issue-service/github.js) for inspiration (particularly user interaction using [Inquirer](https://github.com/SBoudrias/Inquirer.js) for OAuth authentication).

Once you're happy with your implementation, create a new Pull Request and let's all party!

#### Service API

Your module must expose the following API (last 2 methods must be synchronous):

* `meta` is an optional descriptive object with following properties:
  * `desc` (optional) your service short description
  * `repo` (optional) expected format of the "repo" option for this service
  * this object targets human user, and is used to generate output of `github-todos config --services`
* `connect(configuration)`
  * `configuration` contains user configuration
  * returns promise of an API client
* `allIssues(client, repo)`
  * `client` your API client (got from `connect`)
  * `repo` user's "repo" option (same for all other methods)
  * returns promise of `Issue`s
* `findIssueByTitle(client, repo, title)`
  * returns promise of found `Issue`
* `createIssue(client, repo, title, body, labels)`
  * `body` is the text of the issue, in Github-flavored Markdown format
  * `labels` is an array of String, they should be created if necessary (*)
  * returns promise of created `Issue`
* `commentIssue(client, repo, id, comment)`
  * `id` is issue's identifier
  * `comment` is comment's texte, in Github-flavored Markdown format
  * returns promise of created `Comment`
* `tagIssue(repo, id, label)`
  * `id` is issue's identifier
  * `label` is the tag name that should be **added** to issue's labels, this method should not replace but add a new label to the list
  * returns promis of updated `Issue`
* `guessRepoFromUrl(url)`
  * `url` the git remote url
  * returns value for "repo" option, or falsey otherwise
* `getFileUrl(client, repo, path, sha, line)`
  * `path` is project relative path to file
  * `sha` is the commitish to which we want to generate link (*)
  * `line` is the target line number (*)
  * returns the most precise URL available to source file

(*) obviously only if your service supports this feature

#### Data model

* `Issue`
  * `type`:   `String` = `"issue"`
  * `number`: `Number`
  * `url`:    `String`
  * `title`:  `String`
  * `labels`: `Array of String`
* `Comment`
  * `type`:  `String` = `"comment"`
  * `issue`: `Number`
  * `url`:   `String`

#### Additional configuration

You may need to store data in user configuration, as it's done with Github service for OAuth token and API access.

* Prefix your option with service identifier
* Document your options in [doc/cli/help.config.txt](https://github.com/naholyr/github-todos/blob/master/doc/cli/help.config.txt)
* Declare your options in [lib/config.js](https://github.com/naholyr/github-todos/blob/master/lib/config.js):
  * Default values in `module.exports.defaults`
  * Add to `module.exports.globals` if  they should be global
  * Add to `module.exports.booleans` the flag-options

### Test your service

Enable it in a sample repository:

```sh
github-todos config service <your-service>
```

Then create commits, and simulate push:

```sh
DRY_RUN=1 DEBUG=* git push
```

Don't forget to check it generates nice user-friendly documentation in `github-todos list-services`, edit your `meta` to tweak it.

### Template for new issue service

```js
"use strict";

/*
Sample issue service
*/

// Assuming a module already exists to connect to your service API
var Client = require("your-service-api-client");

// Lodash may be useful (partial, partialRight, map, filter, reduce, constant,
// property… are often useful methods with promises)
var _ = require("lodash");

// Promise-friendly wrapper around Inquirer
var ask = require("../ask");

// Configuration layer API, should be useful to automatically save your credentials
// Remember to enable options in lib/config.js
var config = require("../config");


// Exposed API
module.exports = {
  "meta": {
    "desc": "Sample issue service",
    "repo": "user/repository"
  },

  "connect":          connect,
  "findIssueByTitle": findIssueByTitle,
  "allIssues":        allIssues,
  "getFileUrl":       getFileUrl,
  "createIssue":      createIssue,
  "commentIssue":     commentIssue,
  "tagIssue":         tagIssue,
  "guessRepoFromUrl": guessRepoFromUrl
};


// Convert issue to Github-Todos format
function convertIssue (issue) {
  if (!issue) {
    return null;
  }

  return {
    "type":   "issue",
    "number": issue.number,
    "url":    issue.url,
    "title":  issue.title,
    "labels": issue.labels
  };
}

// Convert comment to Github-Todos format
function convertComment (comment) {
  if (!comment) {
    return null;
  }

  return {
    "type":   "comment",
    "issue":  comment.issue,
    "url":    comment.url
  };
}

// This implementation relies on allIssues()
function findIssueByTitle (client, repo, title) {
  title = title.toLowerCase();
  return allIssues(client, repo).then(_.partialRight(_.find, function (issue) {
    return issue.title.toLowerCase() === title;
  }));
}

// Assuming client.getIssues returns promise of issues
function allIssues (client, repo) {
  return client.getIssues(repo).then(function (issues) {
    return issues.map(convertIssue);
  });
}

// Assuming client.createIssue returns a promise of issue
function createIssue (client, repo, title, body, labels) {
  return client.createIssue(repo, title, body, labels).then(convertIssue);
}

// Assuming client.createComment returns a promise of comment
function commentIssue (client, repo, number, comment) {
  return client.createComment(repo, number, comment).then(convertComment);
}

// Assuming client.addLabel returns a promise of issue
function tagIssue (client, repo, number, label) {
  return client.addLabel(repo, number, label).then(convertIssue);
}

// Synchronously generate direct link to file
function getFileUrl (repo, path, sha, line) {
  return "https://my-host.com/" + repo + "/file/" + sha + "/" + path + "#" + line;
}

// Synchronously generate "repo" value from remote url
function guessRepoFromUrl (url) {
  var match = url.match(/my-host\.com[:\/]([^\/]+\/[^\/]+?)(?:\.git)?$/);

  return match && match[1];
}

// Assuming option "my-host.token" has been enabled in "../config.js"
// Assuming client.setToken sets authorization token for next calls
function connect (conf) {
  // Instantiating API client, this is the one that will be passed to other methods
  var client = new Client();

  if (conf["my-host.token"]) {
    // Authorize client
    client.setToken(conf["my-host.token"]);
    // Check token…
    return checkToken(client)
      .then(null, function () {
        // …and create a new one if it failed
        console.error("Existing token is invalid");
        return createToken(client);
      });
  } else {
    // No token found: create new one
    return createToken(client);
  }
}

// Assuming client.checkAuthorization returns a promise of anything, rejected if
// authentication fails
function checkToken (client) {
  return client.checkAuthorization().then(function () {
    // Authentication successful: return client back to connect()
    return client;
  });
}

// Assuming client.createToken returns a promise of string
function createToken (client) {
  return ask([
    {"type": "input",     "message": "Username", "name": "user"},
    {"type": "password",  "message": "Password", "name": "password"}
  ]).then(function (answers) {
    return client.createToken(answers.username, answers.password)
      .then(saveToken)
      .then(function (token) {
        // Authorize client…
        client.setToken(token);
        // …and send it back to connect()
        return client;
      });
  });
}

function saveToken (token) {
  return config.set("my-host.token", token).then(_.constant(token));
}
```