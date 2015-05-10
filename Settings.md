### Basic Settings:

[3ecd2daa]: https://github.com/atom/settings-view/issues/356 "Viewing a package's settings should activate it"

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

### Project Specific Settings:

Create a `_mdwriter.cson` file under your project/blog. Read this [config file][example_config] for an example.

[example_config]: https://github.com/zhuochun/zhuochun.github.io/blob/cb34e3c16d42c52b281c34920ad55bbca223ac23/_mdwriter.cson "zhuochun.github.io"

### Advance Settings:

To change these settings, you need to edit in `Atom -> Your Config` file or in your projects' specific setting files.

- **siteLinkPath**: Define path (string) to a `.cson` file that stores all links added for automatic linking next time. Default uses `markdown-writer-links.cson` in Atom's config directory.
- **frontMatter**: Define front matter (string) used when create new post/draft.
- **codeblock**: Define fenced code block (object). Default uses GitHub's fenced code block.
- **imageTag**: Define image tag inserted (string). Default uses `![alt](img-url)`.
- **projectConfigFile**: Define the project specific `.cson` config file (string). Default uses `_mdwriter.cson`.

This is an example of advance configuration:

```coffee
'markdown-writer':
  # sync the saved links in dropbox
  'siteLinkPath': '/Users/zhuochun/Dropbox/blog/links.cson'
  # use Hexo front matter format
  'frontMatter': """
  layout: <layout>
  title: "<title>"
  date: "<date>"
  ---
  """
  # use Jekyll highlight code block
  # change this requires reload, shift-cmd-P -> Window Reload
  'codeblock':
    'before': '{% highlight %}\n'
    'after': '\n{% endhighlight %}'
    'regexBefore': '{% highlight(?: .+)? %}\n'
    'regexAfter': '\n{% endhighlight %}'
  # use Octopress img tag
  'imageTag': "{% img <align> <src> <width> <height> '{alt}' %}"
```