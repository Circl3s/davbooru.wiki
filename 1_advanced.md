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

Pseudotags are tags that can only be used in search queries and are not stored in the database. They are used to modify the search query in some way. Currently DAVbooru offers the following pseudotags:

- `sort:`
- `path:`
- `album:` (or `pool:`)
- `id:`
- `created:` (or `uploaded:`)
- `updated:` (or `modified:`)

#### sort:

This tag is used to sort the search results. You have to specify the sorting type after the colon, and optional order (ascending or descending) after another colon - descending is the default. It supports following sorting types:

- `id`, `id:asc`, `id:desc` (default, by post ID), `id:around:X`
  - alternatively you can use `newest`, `oldest`, which are the same as `id:desc` and `id:asc` respectively
- `score`, `score:asc`, `score:desc`, or `kudos`, `kudos:asc`, `kudos:desc` (by post score)
- `updated`, `updated:asc`, `updated:desc`, or `modified`, `modified:asc`, `modified:desc` 
- `random` (random order)

Examples:
- `sort:score` - show highest voted first
- `sort:id:asc` - show oldest first
- `sort:random` - show posts in random order, order changes with each refresh
- `sort:id:around:100` - show posts in order from closest to farthest from post with ID 100, so first will be post 100, then 99 and 101, then 98 and 102, etc.

#### path:

This tag is used to filter posts by their path on the WebDAV server. You have to specify the path after the colon. You can use quotes to specify a path with spaces. Note that this will match any part of the file's path or name, not just the directory.

Examples:
- `path:string` - show posts containing `string` in their path or name
- `path:"string with spaces"` - show posts containing `string with spaces` in their path or name
- `path:/directory/` - show posts in `directory` directory and its subdirectories
- `path:.mp4` - show posts with `.mp4` extension
- `-path:.jpg` - show posts NOT with `.jpg` extension

#### album:

Limit search results to posts in a specific album. You have to specify the album ID after the colon. You can also use `pool:` as an alias for `album:`.

Examples:
- `album:1` - show posts in album with ID `1`
- `pool:123` - show posts in album with ID `123`
- `-album:11` - show posts NOT in album with ID `11`

#### id:

Limit search results based on ID ranges. You have to specify the opeartor after the colon, and then the ID after another colon. Optionally you can specify just the ID to show the single post with that ID. Supported operators are:
- `before:`
- `after:`

Examples:
- `id:before:1000` - show posts with IDs lower than 1000
- `id:after:2000 id:before:2500` - show posts with IDs 2001-2499
- `-id:67` - show all posts except the post with ID 67

#### created: and updated:

Limit search results to posts either indexed or modified in a specific time frame. You can also use `uploaded:` and `modified:` as aliases for `created:` and `updated:` respectively.

A post's creation date is when the resource was first indexed by DAVbooru, and its update date is the last time it had its tags changed or kudos sent, or had been added or removed from an album, or if it had no activity since being indexed, then it's the same as its creation date.

You have to specify the operator after the colon, and then the date after another colon. Supported operators are:
- `before:`
- `after:`
- `on:`

And supported dates are:
- `today`
- `yesterday`
- `YYY-MM-DD`

Examples:
- `created:on:yesterday` - show posts that were uploaded yesterday
- `updated:before:today` - show posts that were last modified yesterday or earlier
- `modified:on:today -created:on:today` - show posts that were modified, but NOT uploaded today
- `uploaded:before:yesterday uploaded:after:2025-10-11` - show posts uploaded between the 11th of October 2025 and yesterday

---

## Examples

Combine tags, pseudotags and negations to get more specific results.

- `-tagme path:/videos/` - show (presumably) tagged posts in `videos` directory
- `long_hair album:45 sort:id:asc` - show posts in album 45 tagged with `long_hair` tag, sorted by ID in ascending order (oldest first)
- `1boy 1girl school_uniform sort:random` - show posts tagged with `1boy` and `1girl` tags and `school_uniform` tag, sorted in random order
- `path:"/some path/" -album:12` - show posts in `some path` directory that are not in album 12
- `id:after:2000 id:before:3000 -id:2500 sort:id:around:2500` - show posts with ID 2001-2999 except 2500, starting with posts that were indexed closest in time to 2500

(Of course these examples assume made up tags, what tags are used depends on your DAVbooru configuration.)