##### `Artist.new(sdl3: &mut SDL3, file: &str, ptsize: f32) -> Self`

Creates a new instance of the `Artist` struct by loading a font.

This function initializes a new `Artist` object by opening a font file using the SDL3 and TTF libraries. It takes a mutable reference to the SDL3 context, the path to the font file, and the font size as parameters.

###### Parameters

- ```rust 
sdl3
```: A mutable reference to the SDL3 object that manages the graphical context and rendering.
- `file`: A string slice representing the path to the font file to be loaded.
- `ptsize`: A `f32` value representing the size of the font to be loaded.

###### Returns

Returns a new instance of the `Artist` struct, which contains the loaded font.

###### Notes

Ensure that the provided font file path is valid and that the SDL3 and TTF libraries are properly initialized before calling this function. If the font loading fails, appropriate error handling should be implemented to manage the failure.

##### `Artist.destroy(&self, sdl3: &mut SDL3)`

Releases the resources associated with the font in the `Artist` struct.

This function closes the font that was previously opened and associated with the `Artist` instance. It ensures that the resources are properly cleaned up to prevent memory leaks.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.

###### Notes

This function should be called when the `Artist` instance is no longer needed to ensure that the font resources are released properly. Ensure that the SDL3 and TTF libraries are properly initialized before calling this function. If the font has already been closed or is invalid, appropriate error handling should be implemented to manage such cases.

##### `Artist.drawing(&self, sdl3: &mut SDL3, context: ObserverContext)`

Renders objects and text on the screen.

This function performs the rendering of all game objects and text on the screen using the SDL3 library. It takes a mutable reference to the SDL3 context and an `ObserverContext` that contains information about the current game state, including the objects to be rendered and the text to be displayed on the screen.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.
- `context`: An `ObserverContext` structure that contains information about the current game state, including:
- `renderer`: The renderer used for drawing objects and text.
- `playable`: A reference to the object that the player can control.
- `objects`: A list of objects that should be rendered on the screen.
- `background`: The background that will be displayed behind the objects and text.
- `text`: A string of text that needs to be rendered on the screen.
- `point`: The coordinates where the text will be drawn on the screen.

###### Logic

1. Calls the `draw_objects` method, which is responsible for rendering all game objects on the screen. It takes the renderer, the controllable object, the list of objects, and the background as parameters.
2. Checks if there is text to render. If the length of `context.text` is not zero, it calls the `draw_text` method to render the text on the screen at the specified point.
3. Calls the `sdl3_render_present` function to update the screen and display all changes made in the current frame.

###### Notes

Ensure that the passed parameters are valid and that the SDL3 context and renderer are initialized before calling this function. Incorrect parameters may lead to rendering errors.

##### `Artist.draw_objects(&self, sdl3: &mut SDL3, renderer: *mut c_void, playable: &Collider, objects: &Vec<Collider>, background: (u8, u8, u8, u8))`

Renders game objects and the playable character on the screen.

This function is responsible for setting the rendering color, clearing the screen, and drawing the playable character and other game objects based on their properties. It uses the SDL3 library to perform the rendering operations.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.
- `renderer`: A mutable pointer to the renderer used for drawing objects on the screen.
- `playable`: A reference to the `Collider` object representing the playable character.
- `objects`: A reference to a vector of `Collider` objects representing other game entities.
- `background`: A tuple containing the RGBA values (u8) for the background color.

###### Logic

1. Sets the rendering color to the specified background color using `sdl3_set_render_draw_color`.
2. Clears the rendering target with `sdl3_render_clear`.
3. Checks the `span` property of the `playable` character:
    - If it matches `ARTIST_RECTANGLE`, it creates an `SDL_FRect` for the playable character using its position and size, sets the drawing color to the character's color, and fills the rectangle on the screen using `sdl3_render_fill_rect`.
4. Iterates over the `objects` vector:
    - For each object, it checks the `span` property:
    - If it matches `ARTIST_RECTANGLE`, it creates an `SDL_FRect` for the object using its position and size, sets the drawing color to the object's color, and fills the rectangle on the screen using `sdl3_render_fill_rect`.

###### Notes

Ensure that the `renderer` and `sdl3` context are properly initialized before calling this function. The function assumes that the `playable` and `objects` have valid properties for rendering. If the `span` does not match `ARTIST_RECTANGLE`, the object will not be drawn.

##### `Artist.draw_text(&self, sdl3: &mut SDL3, renderer: *mut c_void, text: String, ptext: [f32; 2])`

Renders text on the screen using the SDL3 and TTF libraries.

This function creates a text rendering engine, generates a texture from the provided text, and draws it at the specified position on the screen.

###### Parameters

- `sdl3`: A mutable reference to the SDL3 object that manages the graphical context and rendering.
- `renderer`: A mutable pointer to the renderer used for drawing the text on the screen.
- `text`: A `String` containing the text to be rendered.
- `ptext`: An array of two `f32` values representing the x and y coordinates where the text will be drawn on the screen.

###### Logic

1. Calls `ttf_create_render_text_engine` to create a text rendering engine using the SDL3 context and the renderer.
2. Uses `ttf_create_text` to generate a texture from the provided `text` string, using the specified font.
3. Calls `ttf_draw_render_text` to draw the generated text texture at the specified position (`ptext[0]` for the x-coordinate and `ptext[1]` for the y-coordinate) on the screen.

###### Notes

Ensure that the SDL3 and TTF libraries are properly initialized before calling this function. The font used for rendering text should be loaded and set in the `self.font` field. If the text rendering fails, appropriate error handling should be implemented to manage the failure.