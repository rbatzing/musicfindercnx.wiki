# Welcome to the #musicfindercnx wiki!

This project is a test bed for developing a means for finding appropriate music from a SoundCloud collection.

## Development Environment

* Heroku - website host
* GitHub - Software repository
* JavaScript - script programming language
* SoundCloud - music repository _(We chose to use SoundCloud as Pandora does not provide any service to our region.)_

## Development Goals

This development has been envisioned as a sequence of multiple development cycles

1. Level 1: Building a multiuser test environment
 1. Develop a staple development environment using GITHUB and HEROKU
 1. Add Support for BootStrap 
 1. Add a search request page
 1. Add Support the SoundCloud API interface
 1. Add JavaScript to parse the SoundCloud search results into 
1. Level 2: Add functions to search by tags
1. Level 3: Add functions to search by back links to music with similar tags
1. Level 4: Add functions to search the lyrics of songs for similarity to required tags
1. Level 5: Add functions to search by back links to music with similar sound texture
1. Level 6: Add functions to find music of appropriate sound texture and meaning to the mood tags selected
1. Level Pie in the Sky: Add a interface to Eliza psychologist software to suggest appropriate mood tags to search 

# Basic Theory of Work

1. The user provides selection criteria for a music type (both mood and genre)
1. An interface converts the search criteria to tags for music that is close to the selection criteria
1. SoundCloud API responds with a playlist of proposed songs
1. A JavaScript interface converts the response into HTML objects that can be clicked and heard.





 
