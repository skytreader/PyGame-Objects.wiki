A.K.A, how to make anything work? This will show you how by discussing almost everything in `core.py`

To get started, first you need to create a...

# GameConfig
`GameConfig` contains settings for games. Right now, there are only four available settings: clock rate, window size, window title, and frame rate. But of course, there's nothing stopping you from subclassing `GameConfig` to add in your own settings. Each setting is actually just a property of `GameConfig`.

To add your own settings, just create new properties and setters, done through [Python decorators](http://www.artima.com/weblogs/viewpost.jsp?thread=240808). It is important that you do them using decorators and not through making class attributes public. You will know why later but, for now, suffice it to say that you must call `self.notify_subscribers()` at the end of every setter.

After deciding your game's settings in `GameConfig`, you can then subclass...

# GameScreen
The constructor for `GameScreen` takes in a single argument for the screen dimensions. Screen dimensions is expressed as an iterable (list, tuple, etc.) which has at least two elements: the width and the height, in that order. By default, in case your iterable has more than two elements, `GameScreen` will expect them to be the first two elements.

`GameScreen` is responsible for loading and drawing all the elements of your screen. Instantiate all PyGame Surfaces in `setup`. Then, override `draw_screen` to draw all that needs to be drawn. At the end, the most you should have with `GameScreen` are some animations. No user control.

Because to add user control you must subclass...

# GameLoopEvents
The constructor for `GameLoopEvents` takes in a `GameConfig` object and a `GameScreen` object. There are several methods in `GameLoopEvents` which you must note.

First, you need to define the condition for which your main [game loop](http://www.koonsolo.com/news/dewitters-gameloop/) should keep on going in method `loop_invariant`. This method simply returns a boolean on whether your loop should proceed or not. By default, this returns `True` so beware the infinite loop.

Next, you need to mind the objects which you need in your loop. Surely, it won't do to instantiate them on every iteration of the loop.