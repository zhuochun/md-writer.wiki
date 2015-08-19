Markdown Writer supports global and project specific configurations!

> These configurations can be added to your Atom's config as well. Project's specific configurations will take priority.

## Setup

Create a `_mdwriter.cson` file under your project/blog. Modify these available settings in it:

``` cson
# static engine of your blog ("general", "jekyll", "hexo", "html", "octopress")
siteEngine: "general"
# absolute path to the root directory of your blog
siteLocalDir: "/path/to/your/local/directory"
# directory to drafts from the root of siteLocalDir
siteDraftsDir: "_drafts/"
# directory to posts from the root of siteLocalDir
sitePostsDir: "_posts/{year}/"
# directory to images from the root of siteLocalDir
siteImagesDir: "images/{year}/{month}/"
# URL to your blog
siteUrl: ""
# URLs to tags/posts/categories JSON file
# Wiki: https://github.com/zhuochun/md-writer/wiki/Settings-for-Front-Matters
urlForTags: ""
urlForPosts: ""
urlForCategories: ""
# file extension of posts/drafts
fileExtension: ".markdown"
# whether rename filename based on title in front matter when publishing
publishRenameBasedOnTitle: false
# filename format of new posts/drafts created
newPostFileName: "{year}-{month}-{day}-{title}{extension}"
# front matter template
frontMatter: """
---
layout: <layout>
title: "<title>"
date: "<date>"
---
"""
# absolute path to a .cson file that stores links added for automatic linking
siteLinkPath: "path/to/links.cson"
# reference tag insert position ("paragraph" or "article")
referenceInsertPosition: "paragraph"
# reference tag indent space (0 or 2)
referenceIndentLength: 2
# image tag template
imageTag: "![<alt>](<src>)"
# text/line styles
# for `regexBefore`, `regexAfter`, DO NOT use capture group, it could break things!
# use non-capturing group `(?:)` instead.
textStyles:
  code: before: "`", after: "`"
  bold: before: "**", after: "**"
  italic: before: "_", after: "_"
  keystroke: before: "<kbd>", after: "</kbd>"
  strikethrough: before: "~~", after: "~~"
  codeblock:
    before: "```\n"
    after: "\n```"
    regexBefore: "```(?:[\\w- ]+)?\\n"
    regexAfter: "\\n```"
lineStyles:
  h1: before: "# "
  h2: before: "## "
  h3: before: "### "
  h4: before: "#### "
  h5: before: "##### "
  ul: before: "- ", regexBefore: "(?:-|\\*|\\d+\\.)\\s"
  ol: before: "0. ", regexBefore: "(?:-|\\*|\\d+\\.)\\s"
  task: before: "- [ ] ", regexBefore: "(?:- \\[ ]|- \\[x]|- \\[X]|-|\\*)\\s"
  taskdone: before: "- [x] ", regexBefore: "(?:- \\[ ]|- \\[x]|- \\[X]|-|\\*)\\s"
  blockquote: before: "> "
```

Read this [config file](https://github.com/zhuochun/zhuochun.github.io/blob/cb34e3c16d42c52b281c34920ad55bbca223ac23/_mdwriter.cson) for an example.
