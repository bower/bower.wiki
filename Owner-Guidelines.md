## Inviting new members

NOTE: To perform this activity you need access to results of [this form](https://docs.google.com/forms/d/1i-Opb-uPdqUBBZQSbngv3Y3bfolG1gbBvtRLfxMnzRE/viewform?c=0&w=1). For now please e-mail [sheerun](mailto:sheerun@sher.pl) for access.

1. Copy new member requests to second card in spreadsheet
2. Add their github logins [@bower/contributors](https://github.com/orgs/bower/teams/contributors)
3. Not that you invited them in spreadsheet
4. Send following e-mail (improve this template if you can)

  > Hey,
  > 
  > We saw you'd like to contribute to Bower, thank you! You are given write access to all of Bower repositories. But please keep in mind that master branches are locked, so you can commit to them only through pull requests. Also, it's safer to work from your fork. Please play nice, and ask other contributors to review your work.
  > 
  > There's another restriction for new contributors: for now can't publish new version of Bower. That's the job of most trusted members, and after appropriate code review. We hope you understand such security policy.
  > 
  > That's it for rules, please read our [Contributor Guidelines](https://github.com/bower/bower/wiki/Contributor-Guidelines) and pick some task you'd like to help with :)
  > 
  > Could you also join our discord chat? https://discord.gg/0fFM7QF0Kpa8CIBN And please don't forget to install native client, so you are in touch with other contributors.
  > 
  > Regards

5. Note that you've sent an e-mail to them

## Posting to Twitter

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

## Releasing bower

If you're ready, just type "npm publish".

The "prepublish" script should guide you, but here are some TODO for each release:

- [ ] Make sure you're using yarn! We need dependency flattening and locking
- [ ] Bump version in package.json
- [ ] Make sure all tests on CI are passing
- [ ] Run `npm test`
- [ ] Run `rm -rf node_modules && yarn --production`
- [ ] Switch to node 0.10 and test bower on application in `test/sample` directory with: `../../bin/bower install`
- [ ] Disable 2FA on npmjs for publishing Bower, so you can publish with npm@3 (newer npms won't work)
- [ ] Switch back to node 8, do **`npm install -g npm@3`** and run `grunt publish`
- [ ] Check second time published version works!
- [ ] Enable 2FA on npmjs for publishing Bower
- [ ] If published version doesn't work or breaks compatibility, unpublish it!