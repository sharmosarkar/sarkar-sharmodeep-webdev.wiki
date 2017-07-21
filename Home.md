# Project Description


### Description 

We are focused on creating a simple and enjoyable website for the music lovers, where they will have the option of searching songs based on artists, keywords and they will be able to see the lyrics of the songs all at one place. Songs and Lyrics together are not that common in a single website. Most users search for lyrics while listening to a song for the first time as it helps to connect with the song. An average music website serves one of the purpose but not both.
Other than searching songs and lyrics, the users will also be able to create their own playlists and mark specific songs as favorites. 
The end users will have the option to follow other users where they will have the option of checking their favorite songs and adding them to their own favorite list. 
The anonymous user will be able to navigate through the whole website and search the songs and lyrics available in the website but they need to be signed to access the songs or the lyrics. 
The Admin apart from the basic CRUD operations will be able to create the trending playlists available to all users and provide them with different statistics like most searched song in a week, top trending song among the users etc. 
The whole website will be a kind of music hub for the music lovers where they will be able to find all the required things in a single place.

### Problem Statement

An average music website either provide the users with songs or the lyrics of that song but they don’t provide both the things in a single place. The end user for this website will be able to search and listen to songs, create playlists, view and search the lyrics all from one place.

### F. Potential Domain objects

Tracks and Artists
Playlist
Status

### G. Potential Human Users

Admin
Anonymous User
Logged in User

### H. 3 Goals the human user can accommodate

Admin
CRUD operations on User
Make Playlist
Check Stats
Users
Songs

Anonymous User
Search
Listen to Track
Listen to Playlist

Logged in User
Favorite Song
Search Songs
Update Status
Listen to Track
See followed user’s playlist
See lyrics
Create playlist
Download Song
Follow User
See Last played track of followed user

### I. relations with another user
user can follow another user
check the last played track of the followed user

### J. User relations with domain objects
User can save the tracks and artists
User can delete the saved tracks and artists
User can update their status
User can delete or change their previous status
User can add tracks to their favorites
User can delete tracks from favorites

### K. Relation with other domain object
Playlist will have a m:n relation with the tracks and artists
Playlist can be deleted or modified with tracks and artists
Status will be connected to User with a 1:n relation
Status can be updated or deleted by the concerned user

### APIs to be used ::

MusicMatch API (https://developer.musixmatch.com/)

Spotify API (https://developer.spotify.com/web-api/)
