Pair Code Update:
submit to staging
Feedback

	•	When a user enters their slack handle, it should save. Currently it doesn't. Additionally, it needs to be elegantly called out that if they mistype their slack handle they can change their slack handle in their profile. 

	•	When a user clicks the pair button, if they have not entered a slack username take them to their account page and use req.flash to show an error stating their slack username is required. 

	•	Instead of taking them to a view that shows the details of what the user wanted to pair on with any additional info, use a media object (see stories and comments for an example) that are clickable and take them directly into a slack conversation with the user. Example url ishttps://freecode.slack.com/messages/@terakilobyte/ 

	•	Additionally, perhaps instead of asking them what they want to pair on, it would just find their current challenge (build this against master for sure, look in courseware.js for how to find a user's current challenge) and list that. Then it could be a toggle-able button. 

	•	Poll the slack api "users.list" once an hour and and if the user isn't online in slack they're removed automatically. 

	•	Poll users signed up for pair programming once an hour and show a popup to the user asking if they're still available to pair. Immediately remove any users that no longer have an active session, allow 5 minutes to respond to popup otherwise. 

