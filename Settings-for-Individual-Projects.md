Markdown Writer supports project specific and [global](https://github.com/zhuochun/md-writer/wiki/Settings) configurations!

> These configurations can be added to your Atom's global config as well. Project's specific configurations will take priority.

## Setup

Open your project in Atom, trigger command `Markdown Writer: Create Project Configs`. This will create a `_mdwriter.cson` file under your project/blog root, with all the [default settings](https://github.com/zhuochun/md-writer/blob/master/lib/config.cson).

Edit any setting you want, then run command `Window: Reload` or use menu: `View -> Developer -> Reload Window` to source the changes.

If you want to fallback some settings to your global configs, remember to delete those settings.

Read this [config file](https://github.com/zhuochun/zhuochun.github.io/blob/cb34e3c16d42c52b281c34920ad55bbca223ac23/_mdwriter.cson) for an example.

Refer to [examples](https://github.com/zhuochun/md-writer/wiki/Settings#example-customizations) 