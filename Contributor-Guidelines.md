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

# Contributors Activities

## Organizing contributors

1. Think of a way you can make our contributors more organized and productive
2. https://www.youtube.com/watch?v=UhRXn2NRiWI

We'll move out the roadblocks to help you achieve it. Get started by emailing team@bower.io

## Labelling new issues

NOTE: You need to be a [contributor](http://goo.gl/forms/P1ndzCNoiG) to perform this task.

It is important you follow all the steps for each selected issue. If you can follow all the steps, it's better leave the issue intact.

1. Select [a random issue without label](https://github.com/bower/bower/issues?q=is%3Aopen+is%3Aissue+no%3Alabel)
2. Is it a bug report? *Don't* mark it with `bug` label yet! We need to confirm it first
  - Did you see duplicate of this issue before? Link to it and close this issue
  - Is this bug report detailed enough to reproduce? If not:
    - Ask for more info, and link to [Report a Bug](https://github.com/bower/bower/wiki/Report-a-Bug)
    - Mark this issue with `requires feedback` label
  - Can you reproduce this error on your machine? If yes:
    - Comment that you were able to reproduce and write more details if you can
    - Mark it with a `bug` label!
    - (optional) Are you able to judge the difficulty of fix?
      - mark it with `level:beginner`, `level:intermediate` or `level:advanced`
  - You cannot reproduce this issue because it is Windows-only?
    - Mark it with `windows` label
    - Mention our @bower/windows team
3. Is it a feature request? Mark it with `enhancement` label and start discussion
  - Most likely we don't need this feature ;-)
  - Sometimes we do need this feature, so it's good to ask to specify it as much as possible
4. Is it a support question?
  - Respond to it if you can and consider adding new paragraph to [troubleshoot wiki](https://github.com/bower/bower/wiki/Troubleshooting)
  - Close it. We don't need support question in issue tracker.
5. Is it a real discussion-like question?
  - Mark it with `question` or `discussion` tag and start actual discussion

Awesome, you are done :dancer:

## Writing code

1. Fork and clone bower locally, run `npm install`, and run tests with `npm test`
2. Select one of the reproduced [bugs](https://github.com/bower/bower/labels/bug)
 - You can also select issues based on difficulty level [beginner](https://github.com/bower/bower/labels/level%3Abeginner), [intermediate](https://github.com/bower/bower/labels/level%3Aintermediate), [advanced](https://github.com/bower/bower/labels/level%3Aadvanced)
3. Make sure you can reproduce bug
4. Write a failing test for this bug
  - you can find integrations tests in [test/commands](https://github.com/bower/bower/tree/master/test/commands)
  - you can run all the tests with `npm test`
  - you can run single test with `mocha test/path/to/some_test.js`
5. Fix this bug and make failing test pass
6. Submit a pull request!
7. Make sure all tests are passing on Travis and Appveyor, fix if necessary
8. Ask and wait for a feedback from @bower/contributors 
9. Fix your pull-request by pushing changes suggested by commenters on pull-request
10. [Squash all your commits](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html) (`git fetch --all && git rebase -i origin/master`)
11. `git push --force` your changes to pull request branch
12. Wait for :shipit: and a merge action from one of Bower's committers

Thank you! :100: 

## Improving code coverage

1. Fork and clone bower locally, run `npm install`, and run tests with `npm test`
2. Select [one of the files with low coverage](https://coveralls.io/builds/4414684) or issue with [coverage](https://github.com/bower/bower/labels/coverage) label
3. Create a new local branch and design a test for the file you've selected in 1.
  - preferably write integration tests in `test/commands` directory
  - you can run single test with something like `mocha test/commands/list.js`
  - before sending pull-request run all the tests with `npm test`
4. Send a pull-request!
5. Make sure all tests are passing on Travis and Appveyor, fix code/tests if necessary
6. Send a pull-request!

*Thank you* :metal:

## Writing code documentation

TODO

## Adding [tests](https://github.com/bower/bower/labels/tests)

TODO

## Testing [windows](https://github.com/bower/bower/labels/windows) issues

TODO

## Periodically reviewing [requires feedback](https://github.com/bower/bower/labels/requires%20feedback) issues.

TODO

## Updating dependencies

TODO

## Refactoring existing code

TODO


# [Owner Guidelines](https://github.com/bower/bower/wiki/Owner-Guidelines)

Follow the link above for instructions for owners of Bower (privileged members).