## FAQs

#### How to disable default key mappings, e.g. `ctrl-alt-[1-5]`?

Go to `Atom -> Open your Keymap`, paste the following:

```coffee
'.platform-darwin atom-text-editor':
  'ctrl-alt-1': 'unset!'
  'ctrl-alt-2': 'unset!'
  'ctrl-alt-3': 'unset!'
  'ctrl-alt-4': 'unset!'
  'ctrl-alt-5': 'unset!'
```

Default mappings can be found in [keymaps/md.cson](https://github.com/zhuochun/md-writer/blob/master/keymaps/keymap.cson).

A list of all commands can also be found [here](https://github.com/zhuochun/md-writer/blob/master/package.json).

## Tips

- Jumping among your posts: `Cmd-t` or `Cmd-p`.
- Markdown Preview: [markdown-preview](https://atom.io/packages/markdown-preview) package.
