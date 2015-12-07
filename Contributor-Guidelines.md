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

# Activities

# Writing code

1. Select one of the reproduced ([bugs](https://github.com/bower/bower/labels/bug))
2. Make sure you can reproduce bug
3. Write a failing test for this bug
  - you can find integrations tests in [test/commands](https://github.com/bower/bower/tree/master/test/commands)
  - you can run all the tests with `npm test`
  - you can run single test with `mocha test/path/to/some_test.js`
4. Fix this bug and make failing test pass
5. Submit a pull request!
6. Make sure all tests are passing on Travis and Appveyor, fix if necessary
7. Ask and wait for a feedback from @bower/contributors 
8. Fix your pull-request by pushing changes suggested by commenters on pull-request
9. [Squash all your commits](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html) and `git push --force` them
10. Wait for :shipit: and merge from one of the committers

Thank you!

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

# Posting to Twitter

We agreed to follow some rules when posting through Twitter account:

1. Above all — Use good judgement when posting. Bower has over 60K followers
2. Keep it positive. Do not use Bower to defend, criticize, or take an opposing position. Use your own personal account for that kind of discussion.
3. Liking/Favoriting is encouraged. Favoriting positive tweets about Bower is a nice way of interacting 1-on-1 with our users. It communicates Bower cares.  But avoid retweeting “compliment” tweets about Bower. Retweeting “I love Bower” isn’t that useful for our users.
4. More tweets are better than no Tweets. It’s okay to:
  - Tweet the same thing twice (Day 1: "new release”, Day 2: “We just released, featuring X”)
  - Share fun Tweets. This one got a good amount of interaction: https://twitter.com/Fetoso/status/583462620319088641
  - Compliment our competitors. If npm has a big release, or did something socially good, acknowledging that shows our good will.
  - Reply to individuals. Use good judgement and keep it positive.

Breaking any of these rules will result in denied access to Twitter account.

Only Bower's [committers](https://github.com/orgs/bower/teams/commiters) (i.e. active members of Bower organisation) can request access to Twitter account. Currently following people have access to Twitter account:

- David DeSandro (desandrocodes@gmail.com)
- Adam Stankiewicz (sheerun@sher.pl)