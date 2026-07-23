# Basics

_This wiki is designed to be viewed directly in app. You can read it on GitHub, but some links and special formatting will not work._

DAVbooru is a simple danbooru-style imageboard for all your private media available over WebDAV.

## Navigating

By default users are able to explore the site and any content available through it as long as the WebDAV server doesn't require them to authorize. They're not able to make any permanent changes without authorizing with DAVbooru using the same login information that DAVbooru is using for indexing, ensuring access must be granted by an admin. If you don't want DAVbooru to be accessible to the public at all, you should configure the reverse proxy accordingly.

---

### Posts

In this view you can freely browse and search through all indexed media arranged in a neat grid of previews. GIFs and videos have short animated previews, and videos have a blue outline - as is tradition. When you click to view a post, you will usually be prompted to log into the WebDAV server that is hosting the resource. Once in post view, you can see all the details:
- its tags
- its score
- its filename and path 
- albums it belongs in
- when it was indexed
- when it was last modified
- its thumbnail
- options to favourite, delete and grant score
- if there is a duplicate file _(if the WebDAV server generates ETags appropriately)_

#### Score
Every user can grant kudos to any post once a day per post. This metric can then be used to find well-liked media.

---

### Albums

You can catalog many posts into ordered collections called albums. These can be useful for browsing photo sets, comics, and more. You can also enter a detailed view of the album, which allows you to see all its posts at a glance, edit its name and description, delete it, add or remove posts and reorder them by simply dragging and dropping. 

---

### Tags

The most important part of any booru. These can be used to precisely describe any indexed media, and then help find them afterwards. DAVbooru's tags are the littlest bit more advanced, since they are **hierarchical**. Let's say you have a parent tag `rectangle` and its child tag `square`. When searching for `square`s, you'll get all the square-tagged media, but when searching for `rectangle`s, you'll get all the rectangle-tagged media, _as well as_ all the square-tagged media, even if they aren't (and can't be) tagged with the parent tag.

By default DAVbooru comes preconfigured with 6 tag categories (`Unknown`, `Meta`, `People`, `Characters`, `Copyright`, and `Content`), and only one tag: [tagme](/tag/1). Every newly indexed post is automatically given this tag to signify it hasn't been manually tagged yet.

---

### Favourites

You can mark posts as favourites, and this list will be stored **locally** for you to browse in this view.

_Be mindful of changing devices or clearing cache, as these favourites will be lost._

---

### Wiki

Here you can learn the intricacies of DAVbooru, as well as this current deployment, as the wiki articles can be modified, deleted and created by anyone who has access to the machine the site runs on.

---

### Search

Enter tags separated by spaces and look up posts. The search only matches the **exact** tag names entered (no partial matches), but this process is somewhat eased by the instant suggestions (press `Tab` to autocomplete the first suggestion). You can learn more in the [advanced](./1_advanced) section.