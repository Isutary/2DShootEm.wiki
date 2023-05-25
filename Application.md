## Application
`Application` class provides access to `SDL_Window` and `SDL_Renderer`.
### Interface
* `static Application* getInstance(SDL_Window* window = nullptr, SDL_Renderer* renderer = nullptr)`
* `static SDL_Window* getWindow(void)`
* `static SDL_Renderer* getRenderer(void)`
### Parameters
* `window` returned by `getWindow`
* `renderer` returned by `getRenderer`
### Return values
* `getInstance` returns pointer to `Application` instance itself
* `getWindow` returns pointer to window
* `getRenderer` returns pointer to renderer
### Exceptions
`getInstance` throws `SDLException`
### Implementation
* `getInstance` initializes `Application` on first call and returns pointer to it, subsequent calls only return pointer
* `getInstance` throws `SDLException` if first call doesn't provide both `window` and `render`
### Remarks
* `Application` is initialized in `initSDL`
* `Application` is implemented as singleton