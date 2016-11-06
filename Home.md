![Project icon](https://github.com/rbatzing/musicfindercnx/blob/master/theme_files/profile.png)
# Welcome to the #musicfindercnx wiki!

This project is a test bed for developing a means for finding appropriate music from a SoundCloud collection. A working site linked to the current code is located at https://musicfindercnx.herokuapp.com/

## Development Environment

* Heroku - website host
* GitHub - Software repository
* JavaScript - script programming language
* SoundCloud - music repository _(We chose to use SoundCloud as Pandora does not provide any service to our region.)_

## Development Goals

This development has been envisioned as a sequence of multiple incremental development cycles. Within GitHub the levels are represented as Milestones and the level subunits as issues. Each subunit will have its own task list.

***
* Level 1: Building a multiuser test environment
 1. Develop a staple development environment using GITHUB and HEROKU
 1. Add Support for BootStrap 
 1. Add a search request page
 1. Add Support the SoundCloud API interface
 1. Add JavaScript to parse the SoundCloud search results into 

* Level 2: Search by text tags

* Level 3: Search by back links to music with similar tags

* Level 4: Search the lyrics of songs for similarity to required tags

* Level 5: Search by back links to music with similar sound texture

* Level 6: Search for both appropriate sound texture and mood tags selected

* Level Infinity: A pie in the sky dream to use an interface like Eliza the psychologist software gain deeper insights into the user's current mood 

***

# Basic Operation of the System

1. The user provides selection criteria for a music type (both mood and genre)
1. An interface converts the search criteria to tags for music that is close to the selection criteria
1. SoundCloud API responds with a playlist of proposed songs
1. A JavaScript interface converts the response into HTML objects that can be clicked and heard.

![System Diagram](https://github.com/rbatzing/musicfindercnx/blob/master/doc/musicfinder.png)

## ERD

![System Diagram](https://github.com/rbatzing/musicfindercnx/blob/master/doc/class.png)

## Some unexplored ideas:

* We feel that mapping between mood and genre may not be enough as it appears that hymns and Christian songs touch us on 4 different levels: 
 
 1. A nogut of truth about God: Good songs have a clear message to the heart: God is good, Jesus cares, He will never leave, etc

 1. The empathetic appeal to a human condition: Good song try to connect with their audience on some emotional level: fear of rejection, loss of loved ones, attacked by friends

 1. The musical texture/genre: Good music appeals to the personal taste in music and keeps us from being bored: foot stomping quick time, slow quiet but moving melody, jazz blues, kpop, etc.

 1. The emotional state that music induces: Good music help us transition into a new better state of mind: epic music driving us to be more courageous, sad melodies that highlight a loss that had great value, the overwhelming celebration that make us forget birth pains, etc.
 
Any mapping system should look into these 4 dimensions.

* If we launch this project in phases, it is possible to use the collective intelligence of our listeners as recorded by their selection preferences to determine which songs are most effective for which moods. When given a choice of several songs, note the songs that are selected first and listened to in their entirety.

* Clicking on a chart of emoticons is a good way to let the listener provide a hint about their current mood. We have used images map to encode the regions and a javascript to handle the rescaling that occurs with a responsive interface.

![Project icon](https://github.com/rbatzing/musicfindercnx/blob/master/theme_files/logo.png)