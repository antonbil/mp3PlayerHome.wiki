Welcome to the mp3PlayerHome wiki!

# Why this app is made
This app is created for a home audio system.
The setup contains a few raspberry pi's that can play audio.
One pi contains a file server (samba) that stores a lot of albums in mp3 that are owned.
mpd-server is used to play the music on the raspberry pi's.

Each raspberry pi is behind an analog audio system to play the music. There is one in the living room, one in the kitchen etc.

On top of that mopidy is used to play additional music.

Each one of the raspberry pi's contains mopidy, to be able to play spotify music.
So actually there are two playlists: mpd playlist and spotify-playlist.
They do work together very well. If you start the spotify playing, the mpd-playing is stopped, and vice versa.

On top of the mpd player is added a system of shortcuts to be able to dive into the music-database.

The basic idea of the player is that you own or play ALBUMS.

This makes up forr very convenient searching and playing. It takes only a few clicks to be able to find the right music.

This copes with one very big drawback of a player like spotify: how to find the music you are used to, if you cannot recall artist-names or album-names in an instant.

# How to use this app
This app is made primarily for own use. So it still contains ip-adresses etc. of a specific system.
To be used ip-addresses must be changed to match your own system. And you also have install mopidy and mpd to every client, and on top of that a samba file server with a specific setup to be able to scroll through the files needed.
