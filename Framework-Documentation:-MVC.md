# Model-View-Controller
PyGame Objects currently follows a Model-View-Controller (MVC) approach, subject to change as we learn more.
Views are taken as the subclasses of `core.GameScreen` while controllers are the subclasses of `core.GameLoopEvents`. There isn't a concrete super class but all models should be Observable (see `core.subscriber_pattern`).

## Models
The model, should be the core of the game. There shouldn't be any PyGame objects in the models. It should be trivial to create a command-line interface for the game using the model.

Models should hold all the logic behind the game. It keeps track of a game's world state.

## Views (and Controllers)
A view is one screen in a game. It is not limited to "one viewable span" though; in a typical RPG, a screen maybe one whole explorable room (that is, when a character goes to another room, that is courtesy of another view).

_To be updated as we go along..._