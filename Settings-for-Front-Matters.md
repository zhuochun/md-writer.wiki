## Setup Custom Fields

1. Add new config `frontMatterCustomFields` to your config. This stores key-value pair (`fieldName: defaultValue`).
2. Update your `frontMatter` template, by reference to the `fieldName`.

```
frontMatterCustomFields:
  author: "Your Name Here"

frontMatter: """
 ---
 layout: "{layout}"
 title: "{title}"
 author: "{author}"
 date: "{date}"
 ---
"""
```

## Setup Tags/Categories/Posts

![Manage Tags](http://i.imgur.com/amt2m0Y.png)

To **manage tags/categories in front matter** or **search published posts when inserting links**, the Markdown-Writer needs to read `JSON` files that contains the following information of your blog:

```json
{
  "tags": [ "tag a", "tag b", "..." ],
  "categories": [ "category a", "category b", "..." ],
  "posts": [ {"title": "post a", "url": "url/to/post/a" } ]
}
```

If you use **Jekyll/Octopress**, download [these scripts](https://gist.github.com/zhuochun/fe127356bcf8c07ae1fb) to your blog, generate and upload your blog again. Setup the full URLs to these files in Settings.

If you use **Hexo**, you can install [hexo-generator-atom-markdown-writer-meta](https://github.com/timnew/hexo-generator-atom-markdown-writer-meta) (Thanks to [@timnew](https://github.com/timnew)). Generate and upload your blog again. Setup the full URLs to these files in Settings.