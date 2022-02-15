
## Login/Signup
***
- `GET /signup`
- `POST /signup`

- `GET /login`
- `POST /login`

## Songs
***
- `POST /songs` : upload a song to the site
- `GET /songs/<int:id>` : get the information about a specific song
- `PUT /songs/<int:id>` : alter information about a song
- `DELETE /songs/<int:id>` : remove a song from the site

- `GET /songs` : get a list of all songs on the site

## Comments
***
- `POST /songs/<int:id>/comments` : post a comment about a specific song on the site
- `GET /songs/<int:id>/comments` : get all of the comments for a specific song on the site
- `PUT /comments/<int:id>` : edit a specific comment
- `DELETE /comments/<int:id>` : delete a specific comment

## Genres

- `GET /genres` : get a list of all the genres
- `GET /genres/<int:id>` : get all of the songs of a specific genre

BONUS ROUTES:

## Playlists

- `POST /playlists` : create a playlist of songs
- `GET /playlists` : get all of the playlists on the site

- `UPDATE /playlists/<int:id>` : alter a specific playlist
- `DELETE /playlists/<int:id>` : delete a specific playlist
- `GET /playlists/<int:id>` : get a specific playlist
- `GET /users/<int:id>/playlists` : get all the playlists created by a specific user

## Following

- `POST /users/<int:id>/followers` : add current user as a follower of specified user
- `GET /users/<int:id>/followers` : get a list of all the followers of the specified user
- `GET /users/<int:id>/following` : get a list of all the users the current user is following

