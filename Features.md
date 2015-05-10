# Features

- **Create new post** with front matters.
- **Create new draft** with front matters.
- **Publish draft** moves file to `_posts` directory, updates `date` and optionally renames the filename using `title` in front matter.
- **Manage blog tags and categories in front matters**.
- **Continue markdown lists** when you press `enter`.
- **Insert link** (`shift-cmd-k`) and **automatically link to the text next time** (My favorite feature from Windows Live Writer).
  - Insert inline link (by default).
  - Insert reference link if title is specified. _Use `-` in title field to create an empty title reference link._
  - Remove link (and its reference) after URL is deleted.
  - Search published posts by title.
- **Insert image** (`shift-cmd-i`), auto-detect images' heights and widths, and optionally copy images to your site's images directory.
- **Insert table** (`markdown-writer:insert-table`), and a shortcut to **jump to next table cell** (`cmd-j cmd-t`).
- **Format table** (`markdown-writer:format-table`).
- **Toggle text styles**:
  - `code` (`cmd-'`)
  - **bold** (`cmd-b`)
  - _italic_ (`cmd-i`)
  - ~~strikethrough~~ (`cmd-h`)
  - `'''codeblock'''` (`shift-cmd-"`)
  - `<kbd>key</kbd>` (`cmd + k`)
  - `- unordered list` (`shift-cmd-U`)
  - `0. ordered list` (`shift-cmd-O`)
  - `> blockquote` (`shift-cmd->`)
  - `- [ ] task list` (`markdown-writer:toggle-task`)
- **Toggle headings**: `ctrl-alt-[1-5]` to switch among `H1` to `H5`.
- **Helper commands**:
  - Jump to previous heading (`cmd-j cmd-p`)
  - Jump to next heading (`cmd-j cmd-n`)
  - Jump to next table cell (`cmd-j cmd-t`)
  - Jump to reference marker/definition (`cmd-j cmd-d`)
- **Project specific settings**.
- **Markdown cheat sheet** (`Markdown Writer: Open Cheat Sheet`).

You can find and trigger all features in:

- Open Command Palette (`shift-cmd-P`), enter `Markdown Writer`
- Or, go to menubar `Packages -> Markdown Writer`.