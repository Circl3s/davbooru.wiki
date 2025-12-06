# Advanced Search

Knowing how to use search is important for getting the most out of any Danbooru-style imageboard. This article will cover advanced search functions.

## Search Syntax

DAVbooru's search syntax is very similar to any other booru's. It's **case insensitive**, tags are matched **exactly as they are written**, and **spaces are used to separate tags**, hence why tag names use underscores instead of spaces (for example: `long_hair` instead of `long hair`).

### Negation

To negate a tag, prefix it with a `-` (minus sign). For example, to search for posts that have the tag `long_hair` but not `short_hair`, use the following search: 
```
long_hair -short_hair
```

---

## Live suggestions

DAVbooru offers live suggestions for tags as you type them in any input that accepts tags. This can help you find the tags you're looking for more easily. The suggestions will pop up after 0.5s of idling, and pressing `Tab` will select the first suggestion.

### Tag abbreviations

Live suggestions also offer tag abbreviations to make typing tags faster. For tags with long names consisting of multiple words, you can use the first letter of each underscore-separated word as an abbreviation. For example, `very_long_tag` can be abbreviated as `vlt`. The live suggestions will show the matching tag, after which you can press `Tab` to autocomplete it.

---

## Pseudotags

Pseudotags are tags that can only be used in search queries and are not stored in the database. They are used to modify the search query in some way. These are limited to one of a given type per query and can't be negated. Currently DAVbooru offers the following pseudotags:

- `sort:`
- `path:`
- `album:` (or `pool:`)

#### sort:

This tag is used to sort the search results. You have to specify the sorting type after the colon, and optional order (ascending or descending) after another colon - descending is the default. It supports following sorting types:

- `id`, `id:asc`, `id:desc` (default, by post ID)
- `score`, `score:asc`, `score:desc`, or `kudos`, `kudos:asc`, `kudos:desc` (by post score)
- `random` (random order)

Examples:
- `sort:score` - show highest voted first
- `sort:id:asc` - show oldest first
- `sort:random` - show posts in random order, order changes with each refresh

#### path:

This tag is used to filter posts by their path on the WebDAV server. You have to specify the path after the colon. You can use quotes to specify a path with spaces. Note that this will match any part of the file's path or name, not just the directory.

Examples:
- `path:string` - show posts containing `string` in their path or name
- `path:"string with spaces"` - show posts containing `string with spaces` in their path or name
- `path:/directory/` - show posts in `directory` directory and its subdirectories
- `path:.mp4` - show posts with `.mp4` extension

#### album:

Limit search results to posts in a specific album. You have to specify the album ID after the colon. You can also use `pool:` as an alias for `album:`.

Examples:
- `album:1` - show posts in album with ID `1`
- `pool:123` - show posts in album with ID `123`

---

## Examples

Combine tags, pseudotags and negations to get more specific results.

- `-tagme path:/videos/` - show (presumably) tagged posts in `videos` directory
- `long_hair album:45 sort:id:asc` - show posts in album 45 tagged with `long_hair` tag, sorted by ID in ascending order (oldest first)
- `1boy 1girl school_uniform sort:random` - show posts tagged with `1boy` and `1girl` tags and `school_uniform` tag, sorted in random order

(Of course these examples assume made up tags, what tags are used depends on your DAVbooru configuration.)