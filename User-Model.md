The User model is both Parcelable and an Entity (for Room implementation). It is also the primary value stored in the database, of which the following columns exist:

* **uid** - identifying integer value unique to each User
* **username** - string value specified by user
* **password** - string value specified by user, no two identical username/password combinations are allowed
* **profile url** - string value linked to users' profile image (not yet implemented)
* **categories** - string value which holds 1-3 categories of the user's choice, each category is separated with a space
* **political affiliation** - double value tracked by system
* **posts upvoted** - integer value tracked by system
