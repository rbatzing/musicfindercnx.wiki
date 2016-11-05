# Welcome to the #musicfindercnx wiki!
![Project icon](https://github.com/rbatzing/musicfindercnx/blob/master/theme_files/profile.png)

This project is a test bed for developing a means for finding appropriate music from a SoundCloud collection.

## Development Environment

* Heroku - website host
* GitHub - Software repository
* JavaScript - script programming language
* SoundCloud - music repository _(We chose to use SoundCloud as Pandora does not provide any service to our region.)_

## Development Goals

This development has been envisioned as a sequence of multiple incremental development cycles


***

### Level 1: Building a multiuser test environment
1. Develop a staple development environment using GITHUB and HEROKU
1. Add Support for BootStrap 
1. Add a search request page
1. Add Support the SoundCloud API interface
1. Add JavaScript to parse the SoundCloud search results into 

### Level 2: Search by text tags

### Level 3: Search by back links to music with similar tags

### Level 4: Search the lyrics of songs for similarity to required tags

### Level 5: Search by back links to music with similar sound texture

### Level 6: Search for both appropriate sound texture and mood tags selected

### Level Pie in the Sky: Use Eliza-like psychologist software gain insights into the mood

***

# Basic Operation of the System

1. The user provides selection criteria for a music type (both mood and genre)
1. An interface converts the search criteria to tags for music that is close to the selection criteria
1. SoundCloud API responds with a playlist of proposed songs
1. A JavaScript interface converts the response into HTML objects that can be clicked and heard.

![System Diagram](https://github.com/rbatzing/musicfindercnx/blob/master/doc/musicfinder.png)

## ERD

![System Diagram](https://github.com/rbatzing/musicfindercnx/blob/master/doc/class.png)

 
