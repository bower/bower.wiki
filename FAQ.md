#### What distinguishes Bower from Jam, Volo or Ender? What does it do better?

Bower is a lower level component than Jam, Volo, or Ender. These managers could consume Bower as a dependency.

Bower's aim is simply to install Git paths, resolve dependencies from a `bower.json`, check versions, and then provide an API which reports on these things. Nothing more. This is a major diversion from past attempts at browser package management.

Bower is working under the assumption that there is a single, common problem in front-end application development: dependency resolution. Past attempts (Jam, Volo, Ender) try to tackle this problem in such a way that they actually end up alienating and further segregating the JavaScript community around transports (Sprockets, CommonJS, RequireJS, regular script tags).

Bower offers a generic, unopinionated solution to the problem of package management, while exposing an API that can be consumed by a more opinionated build stack.



#### Volo is an arguably more established project and works with the GitHub search API. Will it take long for Bower to contain a decent number of packages?

Bower (being a Git powered package manager) should, in theory, be capable of consuming every package that Volo does, with the additional benefit of supporting internal networks and other Git repositories not hosted on GitHub.



#### We recently saw what happened when the main npm registry went down. Is a single point of failure possible for Bower and if so, do you have redundancy planned?

There's no redundancy planned at the moment, as Bower just installs Git URLs. It's up to the URL provider to establish redundancy.



#### Why is it called Bower?

Bower is named after the bowerbird. [Wikipedia explains:](http://en.wikipedia.org/wiki/Bowerbird)

> They are renowned for their unique courtship behaviour, where males build a structure and decorate it with sticks and brightly coloured objects in an attempt to attract a mate.

This video, [The Vogelkop Bowerbird: Nature's Great Seducer](http://www.youtube.com/watch?v=E1zmfTr2d4c), exhibits their enchanting behavior. As you'll see in the video, the bowerbird stashes leaves, bottle caps, berries, dung balls, mushroom heads, etc. This is essentially what Bower the project does - putting together a treasure trove of lots of goodies.

#### How was the logo made?

See: https://gist.github.com/desandro/1c50118441f703f3f6e1



#### Why do I get “command not found” after installation?

See: http://stackoverflow.com/a/15850125/64949



#### How can I use Bower with only `https://` urls and not `git://`?

You might want to use only `https://` git urls in some environments where the `git://` protocol is blocked.

See: http://stackoverflow.com/a/15684898/64949