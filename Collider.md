##### `Collider::new(type_: u32, span: u32, color: (u8, u8, u8, u8), pos: [f32; 2], size: [f32; 2], velocity: f32) -> Self`

Creates a new instance of the `Collider` struct.

This function initializes a `Collider` object with the specified properties, including its type, span, color, position, size, and velocity.

###### Parameters

- `type_`: A `u32` value representing the type of the collider (e.g., block, trigger).
- `span`: A `u32` value that defines the span or range of the collider.
- `color`: A tuple of four `u8` values representing the RGBA color of the collider.
- `pos`: An array of two `f32` values representing the x and y coordinates of the collider's position.
- `size`: An array of two `f32` values representing the width and height of the collider.
- `velocity`: A `f32` value representing the velocity of the collider.

###### Returns

Returns a new instance of the `Collider` struct initialized with the provided values.

###### Notes

Ensure that the `color` values are specified in the range of 0 to 255 for each channel. The `pos` and `size` should be set according to the intended placement and dimensions of the collider in the game world.

##### `Collider.distance_to(&self, object: &Collider) -> f32`

Calculates the Euclidean distance from the current collider to another collider.

This function computes the distance between the current collider and the specified `object` collider. It takes into account the positions and dimensions of both colliders to determine the shortest distance between their edges. If the colliders overlap, the function returns a distance of zero.

###### Parameters

- `object`: A reference to another `Collider` object to which the distance is calculated.

###### Returns

Returns the Euclidean distance as a `f32`. If the two colliders overlap, the function returns `0.0`. Otherwise, it returns the shortest distance between the edges of the two colliders.

###### Functionality

- The function first calculates the horizontal distance (`dx`) between the two colliders. If the current collider is completely to the left or right of the `object`, it computes the distance accordingly. If they overlap horizontally, `dx` is set to `0.0`.

- Next, it calculates the vertical distance (`dy`) in a similar manner. If the current collider is completely above or below the `object`, it computes the distance. If they overlap vertically, `dy` is set to `0.0`.

- If both `dx` and `dy` are `0.0`, indicating that the colliders overlap, the function returns `0.0`. Otherwise, it calculates and returns the Euclidean distance using the Pythagorean theorem.

##### `Collider.overlap(&mut self, size: [f32; 2], object: &Collider)`

Adjusts the position of the object to the nearest edge of the specified collider if the object is detected to be overlapping with it. The function calculates the distances to the left and right edges (dx) and the top and bottom edges (dy) of the collider. If the object is inside the collider, it determines which edge is closest and moves the object accordingly.

###### Parameters

- `size`: An array of two `f32` values representing the width and height of the window.
- `object`: A reference to a `Collider` object that represents the collider to check against.

###### Logic

- The function first checks if the distance to the collider is zero, indicating an overlap.
- It calculates the distances to the left and right edges (dx) and the top and bottom edges (dy) of the collider. If the object is not overlapping, both dx and dy are set to (0.0, 0.0).
- If either dx or dy is not zero, it calculates the minimum distance to the edges.
- It then determines whether the object should be moved horizontally or vertically based on the minimum distance. The object is moved towards the nearest edge while ensuring it remains within the bounds defined by its size.

###### Note

- The function uses absolute values to compare distances and ensure that the object is moved in the correct direction. It also checks the object's position to prevent it from moving out of bounds.

##### `Collider.direction_move(&mut self, max: [f32; 2], direction: Direction)`

Moves the object in the specified direction while checking for global collisions.

This function updates the position of the object based on the provided direction (Left, Top, Right, or Bottom). Before moving, it checks for potential collisions with the boundaries defined by the `max` parameter. If a collision is detected in the specified direction, the object's position is not updated.

###### Parameters

- `max`: An array of two `f32` values representing the maximum boundaries of the area in which the object can move.
	- `max[0]`: The maximum width of the area (e.g., screen width).
	- `max[1]`: The maximum height of the area (e.g., screen height).
- `direction`: An instance of the `Direction` enum that specifies the direction in which the object should move.

###### Functionality

- The function uses a match statement to determine the direction of movement.
- For each direction, it checks if moving in that direction would result in a collision with the boundaries defined by `max` using the `global_collide` method.
- If no collision is detected, the object's position is updated accordingly:
- Moving left decreases the x-coordinate by the object's left velocity (`velocity`).
- Moving up decreases the y-coordinate by the object's top velocity (`velocity`).
- Moving right increases the x-coordinate by the object's right velocity (`velocity`).
- Moving down increases the y-coordinate by the object's bottom velocity (`velocity`).

###### Notes

- Ensure that the `global_collide` method is implemented correctly to accurately detect collisions with the boundaries.
- The velocity should be set appropriately to control the speed of movement in each direction.

##### `Collider.ray_cast(&self, object: &Collider, direction: Direction) -> f32`

Calculates the distance from the current collider to another collider in a specified direction.

This function performs a ray-casting operation to determine the distance between the current collider and the specified `object` collider in the given direction (Left, Right, Top, or Bottom). The distance is calculated as the absolute difference between the edges of the two colliders in the specified direction.

###### Parameters

- `object`: A reference to another `Collider` object to which the distance is calculated.
- `direction`: An instance of the `Direction` enum that specifies the direction in which the distance is measured.

###### Returns

Returns the distance as a `f32` value. The distance represents how far the current collider is from the specified `object` in the given direction.

###### Functionality

- The function uses a match statement to determine the direction of the ray cast.
- For each direction, it calculates the distance based on the positions and dimensions of the current collider and the `object`:
    - **Left**: The distance is calculated as the absolute difference between the left edge of the current collider and the right edge of the `object`.
    - **Right**: The distance is calculated as the absolute difference between the right edge of the current collider and the left edge of the `object`.
    - **Top**: The distance is calculated as the absolute difference between the top edge of the current collider and the bottom edge of the `object`.
    - **Bottom**: The distance is calculated as the absolute difference between the bottom edge of the current collider and the top edge of the `object`.

###### Notes

- Ensure that the `Collider` objects are properly initialized with their positions and dimensions before calling this function.
- The function assumes that the colliders are axis-aligned rectangles.

##### `Collider.global_collide(&self, max: [f32; 2]) -> (bool, bool, bool, bool)`

Checks for collisions with the global boundaries defined by the maximum dimensions.

This function determines whether the current collider is colliding with the global boundaries of the defined area (e.g., the edges of the screen or a game world). It checks if the collider is outside the left, top, right, or bottom boundaries and returns a tuple of boolean values indicating the collision status for each boundary.

###### Parameters

- `max`: An array of two `f32` values representing the maximum dimensions of the area.
    - `max[0]`: The maximum width of the area (e.g., screen width).
    - `max[1]`: The maximum height of the area (e.g., screen height).

###### Returns

Returns a tuple of four boolean values:
- The first value indicates if the collider is colliding with the left boundary (true if colliding).
- The second value indicates if the collider is colliding with the top boundary (true if colliding).
- The third value indicates if the collider is colliding with the right boundary (true if colliding).
- The fourth value indicates if the collider is colliding with the bottom boundary (true if colliding).
###### Functionality

- The function checks the following conditions:
    - **Left Boundary**: Returns true if the left edge of the collider (`self.x`) is less than or equal to `0.0`.
    - **Top Boundary**: Returns true if the top edge of the collider (`self.y`) is less than or equal to `0.0`.
    - **Right Boundary**: Returns true if the right edge of the collider (`self.x + self.w`) is greater than or equal to the maximum width (`max[0]`).
    - **Bottom Boundary**: Returns true if the bottom edge of the collider (`self.y + self.h`) is greater than or equal to the maximum height (`max[1]`).

###### Notes

- Ensure that the `Collider` object is properly initialized with its position and dimensions before calling this function.
- This function is useful for determining if the collider is within the allowed movement area and can be used to prevent it from moving outside the defined boundaries.
