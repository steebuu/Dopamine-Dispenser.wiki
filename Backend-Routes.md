# Backend Routes

## HTML
```ruby
GET / StaticPagesController#root
```
## API Endpoints

### Users
```ruby 
GET /api/users/:id - returns user info 

POST /api/users - user sign up
```
### Session
```ruby
POST /api/session - logs in

DELETE /api/session - logs out
```

### Posts
```ruby
GET /api/posts - returns posts filtered by data/params

GET /api/posts/:id - returns post at id

POST /api/posts - making an post

DELETE /api/post/:id - edits post at id

DELETE /api/posts/:id - deletes post at id
```

### Images 
```ruby
GET /api/images - returns images filtered by data/params

GET /api/images/:id - returns image at id

POST /api/images - posting an image

UPDATE /api/images/:id - edits an image

DELETE /api/images/:id - deletes image at id
```
### Comments
```ruby
GET /api/images/:images_id/comment - returns comment of image at id

POST /api/images/:images_id/comment - posts a comment on image

PATCH /api/images/:images_id/comment - edits comment 

DELETE /api/images/:images_id/comment - removes comment 
```
### Likes
```ruby
GET /api/images/:images_id/likes - returns number of likes for an image

POST /api/images/:images_id/likes - likes an image

DELETE /api/images/:images_id/likes - unlikes an image
```
### Followers
```ruby
GET /api/users/:users_id/followers - returns number of followers for a given user

POST /api/users/:users_id/followers - follows a user

DELETE /api/users/:users_id/followers - unfollows a user 
```