### Summary
Handles entities texture and position.
### Interface
* `Entity(int x, int y, SDL_Texture* texture)`
* `int getX() const`
* `int getY() const`
* `SDL_Texture* getTexture() const`
* `void move(SDL_KeyboardEvent* event)`
### Parameters
* `x` initial coordinate of entity
* `y` initial coordinate of entity
* `texture` of entity
* `event` that called `move`
### Return values
* `getX` returns current `x` coordinate
* `getY` returns current `y` coordinate
* `getTexture` returns pointer to `texture` 
### Implementation
`move` can handle `SDL_SCANCODE_UP`, `SDL_SCANCODE_DOWN`, `SDL_SCANCODE_LEFT` and `SDL_SCANCODE_RIGHT`
### Remarks
* `move` can't move entity out of the view port
* Speed of entity is internally handled by `_speed`