#### How is Bower different to other client-side package managers?

Bower operates at a lower level than previous attempts at client-side package management – such as Jam, Volo, or Ender. These managers could consume Bower as a dependency.

Bower's aim is simply to install packages, resolve dependencies from a `bower.json`, check versions, and then provide an API which reports on these things. Nothing more. This is a major diversion from past attempts at browser package management.

Bower offers a generic, unopinionated solution to the problem of package management, while exposing an API that can be consumed by a more opinionated build stack.



#### Is a single point of failure possible for Bower, as it is for the main npm registry? If so, do you have redundancy planned?

There's no redundancy planned at the moment, as Bower just installs packages. It's up to the package provider to establish redundancy.



#### Why is it called Bower?

Bower is named after the bowerbird. [Wikipedia explains:](http://en.wikipedia.org/wiki/Bowerbird)

> They are renowned for their unique courtship behaviour, where males build a structure and decorate it with sticks and brightly coloured objects in an attempt to attract a mate.

This video, [The Vogelkop Bowerbird: Nature's Great Seducer](http://www.youtube.com/watch?v=E1zmfTr2d4c), exhibits their enchanting behavior. As you'll see in the video, the bowerbird stashes leaves, bottle caps, berries, dung balls, mushroom heads, etc. This is essentially what Bower the project does - putting together a treasure trove of lots of goodies.



#### How was the logo made?

See: https://gist.github.com/desandro/1c50118441f703f3f6e1



#### Why do I get “command not found” after installation?

See: http://stackoverflow.com/a/15850125/64949



#### How can I use Bower with only `https://` urls and not `git://`?

You might want to use only `https://` git urls in some environments where the `git://` protocol is blocked. There are multiple options to do so:

- via [Git](http://stackoverflow.com/a/15684898/64949):
  - `git config --global url."https://".insteadOf git://`
- via [CLI](http://bower.io/docs/config/):
  - `--config.https-proxy=https://github.com`
- via [environment variables](https://github.com/bower/spec/blob/master/config.md):
  - `bower_https_proxy=https://github.com`
- via [.bowerrc](https://github.com/bower/spec/blob/master/config.md#https-proxy):
  - `"https-proxy" : "https://github.com"`