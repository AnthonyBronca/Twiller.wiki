![Screen Shot 2022-06-07 at 12 41 31 AM](https://user-images.githubusercontent.com/95654116/172298519-56e27711-1e64-4124-bd13-8d792a9c35a7.png)


# DB Associations

### Users Table

* Users has many tweets.
* Users has many comments.
* Users has many likes.
* Users has many retweets.
* Users has many followers.
* Users has many followings.
* users has many replies.


### Tweets Table

* A tweet belongs to a single user.
* A post has many likes.
* A post has many comments.
* A post has many retweets.

### Comments Table

* A comment belongs to one user.
* A comment belongs to one post.
* A comment has many replies

### Likes Table

* A like belongs to one user.
* A like belongs to one tweet.

### Retweet Table

* A retweet belongs to one tweet
* A retweet belongs to one user

### Follows Table

* A follower belongs to one user
* A following belongs to one user

### Images Table

* An image belongs to a tweet

### Replied Table

* A reply belongs to a user
* A reply belongs to a tweet
* A reply belongs to a comment