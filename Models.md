## User

* Has many Feeds
* Must have an email address, which acts as the user name
* **Does not check if it is a valid email address**
* The email address must be unique
* Must have a password
* Uses BCrypt passwords

## Feeds

* Has many Articles
* Must have a url
* Url must be unique in the context of the current user

####update()
Attempts to parse the url as an RSS feed or Atom Feed. It will update the feed title, feed description, and save every new Article found. Article uniqueness is determined by the link to the Article. If something goes awry, it will return `false`. If the update is completed successfully, it will return `true`. 

####self.get(user_id, arguments)
Returns `self.find(args[:id])` unless the Feed does not belong to the user or the Feed does not exist. In either of those cases, `nil` will be returned.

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