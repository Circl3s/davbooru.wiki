# Using the Wiki

By default, when launching DAVbooru for the first time, it will download the default wiki articles from [GitHub](https://github.com/Circl3s/davbooru/wiki) into the `public/articles/default` directory. You can then edit them as you see fit, or delete them and create your own. Best practice is to create custom wiki articles in the `public/articles` directory, and leave the default articles in the `public/articles/default` directory, letting you update or redownload them with the `--update-wiki` flag.

## Formatting

DAVbooru's wiki articles use Markdown for formatting. You can use any Markdown syntax you see fit, but there are a few additional features:

### Titles and the table of contents

The table of contents of the wiki on the left (or at the bottom on mobile) is generated automatically from the titles of the wiki articles. The titles are the first line of the article, and they should be formatted as 
```
# Title
```
Note that these are sorted alphabetically **by filename**, not by title, and default articles are at the top of the list. This lets you arrange them however you see fit by simply renaming files, for example by adding numbers to the start of the filename (as is the case with the default articles).

### Tag links

Creating a link to an existing tag with either inline or reference-style Markdown syntax will format the link with appropriate color and tooltip with the tag's description. For example, `[tagme](/tag/1)` will look like this: [tagme](/tag/1).

---

## Suggestions

Other than learning basic functions of DAVbooru, you can use custom wiki articles however you like. Here are some ideas:

- Create a guide for your users
- Keep a changelog
- Create a blog
- Write captivating stories