# Backend Routes

## HTML
*     GET / StaticPagesController#root

## API Endpoints

### Users
*     GET /api/users/:id - returns user info
*     POST /api/users - user sign up

### Session
*     POST /api/session - logs in 
*     DELETE /api/session - logs out

### Images 
*     GET /api/images - returns images filtered by data/params
*     GET /api/images/:id - returns image at id
*     POST /api/images - posting an image
*     DELETE /api/images/:id - deletes image at id

### Comments
*     GET /api/images/:id/caption - returns caption of image at id
*     POST /api/images/:id/caption - posts a comment on image
*     PATCH /api/images/:id/caption - edits caption 
*     DELETE /api/images/:id/caption - removes caption 

### Likes
*     GET /api/images/:id/likes - returns number of likes for an image
*     POST /api/images/:id/likes - likes an image
*     DELETE /api/images/:id/likes - unlikes an image

### Followers
*     GET /api/users/:id/followers - returns number of followers for a given user
*     POST /api/users/:id/followers - follows a user
*     DELETE /api/users/:id/followers - unfollows a user 