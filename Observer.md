##### `Observer::new(sdl3: &mut SDL3, playble: Collider, scenes: HashMap<u64, Scene>, size: [f32; 2], iflags: u32, wflags: u64) -> Self`

Creates a new instance of the `Observer` struct and initializes the SDL3 context.

This function sets up the SDL3 environment, creates a window and a renderer, and initializes the necessary components for the application. It takes parameters for the playable character, scenes, window size, and various flags for initialization.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.
- `playable`: A `Collider` object representing the playable character in the game.
- `scenes`: A `HashMap` containing the scenes of the game, indexed by unique identifiers.
- `size`: An array of two `f32` values representing the width and height of the window.
- `iflags`: A `u32` value representing initialization flags for SDL3.
- `wflags`: A `u64` value representing window creation flags.

###### Returns

Returns a new instance of the `Observer` struct, which contains the initialized state of the application.

###### Logic

1. Initializes the SDL3 context with the provided initialization flags using `sdl3_init`.
2. Initializes the TTF subsystem with `sdl3_ttf_init`.
3. Creates an empty `HashSet` for events and an empty `HashMap` for keyboard mappings.
4. Creates a window using `sdl3_create_window`. If the window creation fails (i.e., the window pointer is null), it calls `sdl3_quit` and panics with an error message.
5. Creates a renderer using `sdl3_create_renderer`. If the renderer creation fails (i.e., the renderer pointer is null), it destroys the window, calls `sdl3_quit`, and panics with an error message.
6. Constructs and returns a new `Observer` instance with the initialized components.

###### Notes

Ensure that the SDL3 and TTF libraries are properly linked and initialized before calling this function. The provided window size should be valid, and the flags should be set according to the desired behavior of the application.

##### `Observer.destroy(&self, sdl3: &mut SDL3)`

Releases the resources associated with the `Observer` struct.

This function cleans up the SDL3 context by destroying the renderer and window, and quitting the TTF and SDL3 subsystems. It ensures that all resources are properly released to prevent memory leaks.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.

###### Notes

This function should be called when the `Observer` instance is no longer needed to ensure that all associated resources are released properly. It is important to call this function to avoid memory leaks and ensure that the SDL3 and TTF subsystems are properly shut down. Ensure that the SDL3 context is valid before calling this function.

##### `Observer.observer_to_artist_context(&self) -> ObserverContext`

Converts the current state of the `Observer` into an `ObserverContext`.

This function constructs and returns an `ObserverContext` that encapsulates the current rendering state, including the renderer, playable character, game objects, background, text, and the position for rendering text. It retrieves the relevant data from the current scene based on the `current_scene` index.

###### Returns

Returns an `ObserverContext` struct containing the following fields:
- `renderer`: The renderer used for drawing.
- `playable`: The playable character in the game.
- `objects`: A vector of game objects from the current scene.
- `background`: The background color or texture for the current scene.
- `text`: The text to be rendered in the current scene.
- `point`: The coordinates where the text will be drawn.

###### Panics

This function will panic if the `current_scene` does not exist in the `scenes` map, as it calls `unwrap()` on the result of `get()`. Ensure that the `current_scene` is valid before calling this function.

###### Notes

This function is useful for passing the current rendering context to other components responsible for drawing, such as the artist or rendering engine.

##### `Observer.proceed_events(&mut self, sdl3: &mut SDL3)`

Processes input events and updates the state of the `Observer`.

This function checks for keyboard events and updates the position of the playable character based on user input. It handles scene changes, exits, and movement in four directions (left, top, right, bottom). The function also checks for collisions with other objects in the scene.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.

###### Logic

1. Retrieves the current scene's objects that are of type `COLLIDER_BLOCK` and stores them in a vector for collision detection.
2. Checks if the keyboard has been initialized. If not, it prints a warning and returns early.
3. Iterates over the objects in the current scene and checks for overlaps with the playable character.
4. Checks for specific keyboard events:
    - If the `OBSERVER_CHANGE_SCENE_EVENT` is triggered, it changes to the next scene if it exists, pausing for one second afterward.
    - If the `OBSERVER_EXIT_EVENT` is triggered, it pushes a quit event to the SDL3 event queue.
    - For movement events (`OBSERVER_MOVE_LEFT_EVENT`, `OBSERVER_MOVE_TOP_EVENT`, `OBSERVER_MOVE_RIGHT_EVENT`, `OBSERVER_MOVE_BOTTOM_EVENT`), it checks if the playable character can move in the specified direction based on collision detection with other objects. If movement is allowed, it updates the playable character's position.

###### Notes

Ensure that the keyboard mapping is properly initialized before calling this function. The function assumes that the `playable` character and objects have valid properties for collision detection and movement. If any of the scene or object data is invalid, the function may panic due to the use of `unwrap()`.

##### `Observer.default_keyboard(&mut self)`

Initializes the default keyboard mappings for the `Observer`.

This function sets up a `HashMap` that maps specific keyboard events to their corresponding SDL key codes. The default mappings are as follows:
- `OBSERVER_MOVE_TOP_EVENT` is mapped to the 'W' key.
- `OBSERVER_MOVE_LEFT_EVENT` is mapped to the 'A' key.
- `OBSERVER_MOVE_BOTTOM_EVENT` is mapped to the 'S' key.
- `OBSERVER_MOVE_RIGHT_EVENT` is mapped to the 'D' key.
- `OBSERVER_EXIT_EVENT` is mapped to the 'Escape' key.
- `OBSERVER_CHANGE_SCENE_EVENT` is mapped to the 'Q' key.

###### Notes

This function should be called to set up the keyboard mappings before processing any input events. It is important to ensure that the keyboard is properly initialized to allow for user interaction with the application.

##### `Observer.resize(&mut self, size: [f32; 2])`

Handles resizing of the game window and adjusts the sizes and positions of the playable character and all objects accordingly.

This function is responsible for updating the dimensions and positions of the playable character and all other objects in the game when the window size changes. It calculates the scaling factors based on the new window size and applies these factors to resize the playable character and objects.

###### Parameters

- `size`: An array of two `f32` values representing the new size of the window.
    - `size[0]`: The new width of the window.
    - `size[1]`: The new height of the window.

###### Functionality

- The function calculates the scaling factors (`sc_x` and `sc_y`) for the width and height based on the ratio of the current window size to the new size.
- It then calls `resize_playable` to adjust the size and position of the playable character according to the calculated scaling factors.
- After that, it calls `resize_objects` to resize and reposition all other objects in the game.
- Finally, it updates the current window size to the new size.

###### Notes

- Ensure that the `resize_playable` and `resize_objects` methods are called after calculating the scaling factors to maintain the correct proportions of the game elements.
- This function assumes that the `playable` character and `objects` are properly initialized before resizing.

##### `Observer.resize_playable(&mut self, sc_x: f32, sc_y: f32)`

Resizes the playable character based on the scaling factors.

This function adjusts the width, height, and position of the playable character according to the provided scaling factors. It ensures that the character maintains its proportions relative to the new window size.

###### Parameters

- `sc_x`: The scaling factor for the width.
- `sc_y`: The scaling factor for the height.

###### Functionality

- The function updates the width and height of the playable character by dividing them by the respective scaling factors.
- It also updates the x and y positions of the playable character to maintain its position relative to the new window size.

###### Notes

- This function should be called as part of the resizing process to ensure the playable character is correctly resized.

##### `Observer.resize_objects(&mut self, sc_x: f32, sc_y: f32)`

Resizes all objects in the game based on the scaling factors.

This function adjusts the width, height, and position of all objects in the game according to the provided scaling factors. It ensures that all objects maintain their proportions relative to the new window size.

###### Parameters

- `sc_x`: The scaling factor for the width.
- `sc_y`: The scaling factor for the height.

###### Functionality

- The function iterates over all objects and updates their width, height, and positions by dividing them by the respective scaling factors.

###### Notes

- This function should be called as part of the resizing process to ensure all objects are correctly resized.