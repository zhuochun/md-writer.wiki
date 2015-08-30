### Basic Settings

Basic settings are available in settings. To go to Settings: `cmd-,` -> Packages -> Markdown-Writer -> Settings.

> If you do not see any settings (due to a [Atom's bug][3ecd2daa]), please activate Markdown-Writer using command (e.g. Open Cheat Sheet). Then close and reopen the Settings page.

  [3ecd2daa]: https://github.com/atom/settings-view/issues/356 "Viewing a package's settings should activate it"

The list of default configurations:

- **siteEngine**: The static engine of your blog.
- **siteLocalDir**: The path to the directory of your blog.
- **siteDraftsDir**: The sub-path to your drafts from the `siteLocalDir`. Default is `_draft/`.
- **sitePostsDir**: The sub-path to your posts from the `siteLocalDir`. Default is `_posts/{year}`. You can use `{year}`, `{month}` and `{day}`.
- **siteImagesDir**: The sub-path to your images from the `siteLocalDir`. Default is `images/{year}/{month}/`.
- **newPostFileName**: The filename format of new posts created. Default is `{year}-{month}-{day}-{title}{extension}`.
- **fileExtension**: The file extension of your posts/drafts. Default is `.markdown`.
- **urlForTags**: The URL to tags `JSON` file. Refer to next section.
- **urlForPosts**: The URL to posts `JSON` file. Refer to next section.
- **urlForCategories**: The URL to categories `JSON` file. Refer to next section.

### Project Specific Settings

Create a `_mdwriter.cson` file under your project/blog. Refer to [this full documentation](https://github.com/zhuochun/md-writer/wiki/Settings-for-individual-projects).

### Global Advance Settings

For all settings listed in project specific settings section, you can set them globally.

Edit in `Atom -> Your Config` file, find `'markdown-writer':` key and append the configurations under it.

This is an example of advance configuration:

``` cson
'markdown-writer':
  # sync the saved links in dropbox
  'siteLinkPath': '/Users/zhuochun/Dropbox/blog/links.cson'
  # use Hexo front matter format
  'frontMatter': """
  layout: "custom-layout"
  title: "<title>"
  date: "<date>"
  ---
  """
  'textStyles':
    # use _ for italic
    'italic': 'before': "_", 'after': "_"
    # use Jekyll highlight code block
    'codeblock':
      'before': '{% highlight %}\n'
      'after': '\n{% endhighlight %}'
      'regexBefore': '{% highlight(?: .+)? %}\n'
      'regexAfter': '\n{% endhighlight %}'
    # use Octopress img tag
    'imageTag': "{% img <align> <src> <width> <height> '{alt}' %}"
```
