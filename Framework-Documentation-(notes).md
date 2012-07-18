# Model-View-Controller
The model, should be the core of the game. There shouldn't be any PyGame objects in the models. It should be trivial to create a command-line interface for the game using the model.

Views and Controllers are quite coupled with each other. Controllers expect some elements from views, and views may expect some elements from controllers.

## Models
Models should hold all the logic behind the game. It keeps track of character healths, character positions, world states, etc.

## Views (and Controllers)
A view is one screen in a game. It is not limited to "one viewable span" though; in a typical RPG, a screen maybe one whole explorable room (that is, when a character goes to another room, that is courtesy of another view).

_To be updated as we go along..._