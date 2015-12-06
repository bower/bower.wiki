# Bower's repositories

Bower contributors support following repositories:

- [bower/bower](https://github.com/bower/bower) Main `bower` tool you all know
- [bower/config](https://github.com/bower/config) Used by `bower` to read `.bowerrc`
- [bower/json](https://github.com/bower/json) Used by `bower` to read `bower.json`
- [bower/endpoint-parser](https://github.com/bower/endpoint-parser) Used by `bower` to parse "dependencies" in bower.json
- [bower/logger](https://github.com/bower/logger) Used by `bower` to log things
- [bower/decompress-zip](https://github.com/bower/decompress-zip) Used by `bower` to decompress zip packages
- [bower/spec](https://github.com/bower/spec) Specification of both `.bowerrc` and `bower.json`
- [bower/registry](https://github.com/bower/registry) Bower's registry [bower.herokuapp.com](http://bower.herokuapp.com/packages)
- [bower/registry-client](https://github.com/bower/registry-client) Programmatic API for accessing registry, used by `bower`
- [bower/bower.github.io](https://github.com/bower/bower.github.io) The main website [bower.io](http://bower.io)
- [bower/search](https://github.com/bower/search) Front-end for search website [bower.io/search](http://bower.io/search)
- [bower/search-server](https://github.com/bower/search-server) Back-end for search server
- [bower/stats](https://github.com/bower/search) Front-end for stats of Bower [bower.io/stats](http://bower.io/stats)
- Also any dependencies of above repositories

# Bower's infrastructure

All services of Bower are hosted on Heroku:

- bower.herokuapp.com - hosts registry of packages (name to url mappings)
- bower-component-list.herokuapp.com - backend for [bower.io/search](http://bower.io/search)
- bower-server-etl.herokuapp.com - backend for [bower.io/stats](http://bower.io/stats)

# Pull Requests

When adding a pull request, be sure to include information regarding the change that is part of the pull request. The meta information should include something along the lines of the following:

- A `Code Reviewed by: Name <email>` line in the body of the commit message that list those who have reviewed the code you are committing.
- A `Issue #<number>:` line that references the full GitHub URL of issue thread so it's easy to trace a commit back to the
  conversation that led up to that change

# Issue Handling

## Check the Labels

We have added three labels that we hope will get you straight into the issues that you would be interested in. When looking at issues with these tags, the tags represent the level of effort for the issue and what level of working with Bower and other Node applications one has.

[`Level: Beginner`](https://github.com/bower/bower/labels/level%3Abeginner) : If you have not contributed to Bower, or any other open source project for that matter, this would be a great place to start. These issues have minimal effort that will allow someone to start contributing right away.

[`Level: Intermediate`](https://github.com/bower/bower/labels/level%3Aintermediate) : Some of you have contributed to other open source projects, possibly Bower. These issues are perfect for you if you have contributed to open source and want an issue that has more complex effort than a beginner issue. Knowledge of Node and unit testing is important for this level and for [`Level: Advanced`](https://github.com/bower/bower/labels/level%3Aintermediate).

[`Level: Advanced`](https://github.com/bower/bower/labels/level%3Aadvanced) : We do have issues that are always on the board for current version of Bower and upcoming releases. Here we need developers who are willing to dip deep into the issue, make the changes to get the actual result and show the passing test for the changes that is needed.

We suggest that you start small in the level that you choose and move forward if you find yourself enjoying working on the Bower code base. 

## Information Check

Ensure issue has enough information to allow a developer to replicate the issue on her machine. If the information provided is insufficient, respond with: 

> Please review https://github.com/bower/bower/blob/master/CONTRIBUTING.md#bug-reports and update this issue with more information.

## Support Check

We cannot provide user support for bower. Respond with:

> We cannot provide support for bower usage. Please review the documentation http://bower.io/ and/or http://stackoverflow.com/search?q=bower. 

## Final Stage

The issue has been reviewed and found to both provide sufficient information for a developer to work on or is an interested suggestion / question / comment.

 - Label issue appropriately (bug, pull requests welcome etc)
 - Do not assign the issue to a contributor, instead /cc them e.g. `/cc @faceleg`