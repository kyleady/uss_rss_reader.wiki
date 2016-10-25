Every page has a side bar. It provides a Home link to `/`. If a user is signed in, it will provide a link to view the User, `/user`. If no user is signed in, in place of the link to the User there will be one link to Sign In, `/user/sign_in`, and one link to create a new User, `/user/new`. Below this is a link to every feed the user has, if any. Below this is a field and + button to create a new Feed. If the Feed's URL is invalid, it will redirect to `/feeds/new` with a warning.

## Welcome

####`/welcome/index` or `/`
Displays the latest articles updated for the current user. If there is no current user, the list is blank.

## User

####`/user/sign_in`
Contains an email address and password field along with a Log In button. If the information is incorrect, it will redirect here with a warning that something was invalid. If the information is correct, it will redirect to the home page, `/`.

####`/user/new`
Contains an email address, password, and password confirmation field along with a Create User button. If the email address is unique and the password matches the confirmation password, a new User is created, the User is signed into, and it redirects to the home page, `/`. If any of the information is not valid, it will redirect here with a warning of what was invalid. 

####`/user`
Displays the user email, offers a link to Log Out, and a button to permanently delete the User. If the button to delete the User is clicked, there will be a confirmation Dialog to provide one more check against accidents.

## Feeds

####`/feeds`
Creates a link to every Feed owned by the current user. At the end of the list is a link to create a new Feed, `/feeds/new`

####`/feeds/new`
Offers a field to input the Feed URL and a button to submit the new Feed. At the bottom is a link to the current list of feeds, `/feeds`. If an invalid URL is submitted, it will redirect here with a warning. If a valid input is input, it will redirect to the Feed, `/feeds/:id` after updating the Feed.

####`/feeds/:id`
Lists the Feed URL, the Feed description, and a link to every Article that belongs to it, `/feeds/:feed_id/articles/:id`. At the very bottom is a link to the list of Feeds, `/feeds`

## Articles

####`/feeds/:feed_id/articles/:id`
Displays the Article title, description, link, author, and publication date. At the very bottom is a link back to the Feed it belongs to, `/feeds`.