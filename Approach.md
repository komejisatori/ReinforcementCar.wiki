## Car Game Framework
We use `pygame` library to construct our game framework.
[pygame](https://www.pygame.org/news) is a mature game framework, which has encapsulated most of methods to help construct a interective game.
> Pygame is a set of Python modules designed for writing video games. Pygame adds functionality on top of the excellent SDL library. This allows you to create fully featured games and multimedia programs in the python language.

We split game into several different states, and in one state we will enter a while loop, which iteratively a cycle for a fixed interval. In each cycle, the framework will handle the events triggered by pygame event machanism, and render the latest ui content. That makes up the core logic of our game.

## Draw the track of match
We need a feature for player to customize the track of match.
We define the track as two polylines, and the procedure to customize the track is to draw the polylines respectively. User can use mouse to draw the line, where left lick is to draw next point and right click is to delete previous point. The framework will listen to the event trigger by user's mouse event, and record the position of mouse to render the track in the screen.
The illustration text in the screen will also help player know how to draw the track.


## xxx