# My game display is flickering.

Check your GameScreen `draw_screen` and `draw_unchanging` methods that they are not calling `pygame.display.flip()` or `pygame.display.update()`. Note that in any of your drawing code, you are not supposed to call `pygame.display.flip()` or `pygame.display.update()`.

# Some components of my game is not rendering.

Make sure that all rendering in your game happens within your GameScreen's `draw_screen` and `draw_unchanging` methods and nowhere else.

# My game is not rendering. At all.

Make sure that you instantiated the super class of all the framework components. Specifically, `GameLoopEvents` must be instantiated (via super calls) and that its `loop_events` method must be called. However, as it stands, there should be no reason to override `loop_events`.