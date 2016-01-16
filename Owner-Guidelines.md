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

NOTE: You need to member of [bower/release-managersb] team to do this task.

All steps are important! Be careful!

- [ ] Make sure you're using npm 3! We need dependency flattening for Windows (too long paths).
- [ ] Update CHANGELOG.md
- [ ] Update version in package.json
- [ ] Make sure all tests on CI are passing
- [ ] `npm test`
- [ ] `rm -rf node_modules && npm install --production`
- [ ] Check bower works on dummy project
- [ ] npm publish
- [ ] Check second time published version works

# [Owner Guidelines](https://github.com/bower/bower/wiki/Owner-Guidelines)

Follow the link above for instructions for owners of Bower (privileged members).