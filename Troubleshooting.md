## Windows installation

To use Bower on Windows, you must install
[msysgit](http://msysgit.github.io/) correctly. Be sure to check the
option shown below:

![msysgit](http://f.cl.ly/items/2V2O3i1p3R2F1r2v0a12/mysgit.png)

Note that if you use TortoiseGit and if Bower keeps asking for your SSH
password, you should add the following environment variable: `GIT_SSH -
C:\Program Files\TortoiseGit\bin\TortoisePlink.exe`. Adjust the `TortoisePlink`
path if needed.

## Ubuntu installation

To use Bower on Ubuntu, you might need to link `nodejs` to `node`:

```
sudo ln -s /usr/bin/nodejs /usr/bin/node
```

## `bower install` issues

#### “command not found”

If you've run `npm install -g bower` and that completes with no errors but `bower install` throws a “command not found” error, bower is most likely not in your path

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