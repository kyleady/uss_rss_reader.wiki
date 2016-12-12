## User

* Has many Feeds
* Must have an email address, which acts as the user name
* **Does not check if it is a valid email address**
* The email address must be unique
* Must have a password
* Uses BCrypt passwords

## Feeds

* Has many Articles
* Must have a Url
* Url must be unique in the context of the current user
* Feeds that are slated for deletion will not count against Url uniqueness

####update()
Attempts to parse the url as an RSS feed or Atom Feed. It will update the feed title, feed description, and save every new Article found. Article uniqueness is determined by the link to the Article. If something goes awry, it will return `false`. If the update is completed successfully, it will return `true`.

If the feed title changes it will make the assumption that the feed is new and is updating synchronously. It will hand off the work to SuckerPunch of updating the individual articles by running update() again asynchronously.

If a feed is flagged with `removing` it will delete it instead of updating the feed. This is done to avoid issues with a feed being deleted synchronously while it is being updated asynchronously.

####self.get(user_id, arguments)
Returns `self.find(args[:id])` unless the Feed does not belong to the user or the Feed does not exist. In either of those cases, `nil` will be returned.

####show()
Uses Websockets to send the html of the partial _feed.html.erb. Websockets will add the partials to containers with `class='feed_links'`.

####hide()
Uses Websockets to replace the html within containers with `class='feed_#{feed_id}'` and `class='feed_link_#{feed_id}'` with no html at all, removing it from the user's view.

## Articles

* After creation of an Article, it will default all of the following values to an empty string
  * `title`
  * `description`
  * `link`
  * `author`
  * `pub_date`

####read(setViewed)
Marks the Article as having been read by the user. `setViewed` defaults to `true`, but can be overwritten to `false`.

####viewed?()
Returns whether or not this Article has been read by the user.

####self.get(user_id, arguments)
Returns `self.find(args[:id])` unless the Article does not belong to the user (through the Feed that the Article belongs to) or the Article does not exist. In either of those cases, `nil` will be returned.

####show()
Uses Websockets to send the html of the partial _article.html.erb. Websockets will add the partials to containers with `class='articles_#{feed_id}'` and `class='article_links_#{feed_id}'`. If the article is unread, it will also add the partial to `class='articles_unread'` and `class='article_links_unread'`.

####hide()
Uses Websockets to replace the html within containers with `class='article_#{article_id}'` and `class='article_link_#{article_id}'` with no html at all, removing it from the user's view.