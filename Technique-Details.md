## Game UI Rendering
We use the interfaces provided by `pygame` library to render the ui.
For example, 
- use `pygame.display` to contain the whole panel of game ui;
- use `pygame.draw.aaline`, `pygame.draw.rect`, `pygame.draw.aapolygon` to draw a line, a rectangle and a polygon;
- use `pygame.Surface` class to load external image resources.

## Game Status Controll
We split the procedure of game into several different states, such as `NotStarted`, `Running`, `ModelWin`, `UserWin` and `Destroyed`, and then regard the game as a finite-state machine.
In each state, we use its own process logic to handle the ui rendering and interactive input. Under a certain condition, the game state will transfer to another and process the next one.

## xxx