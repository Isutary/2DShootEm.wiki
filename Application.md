### Summary
[`Application`](https://github.com/Isutary/DesignPatterns/wiki/Application) class provides access to `SDL_Window` and `SDL_Renderer`.
### Interface
* `static Application* getInstance(SDL_Window* window = nullptr, SDL_Renderer* renderer = nullptr)`
* `static SDL_Window* getWindow()`
* `static SDL_Renderer* getRenderer()`
### Parameters
* `window` returned by `getWindow`
* `renderer` returned by `getRenderer`
### Return values
* `getInstance` returns `Application*`
* `getWindow` returns `SDL_Window*`
* `getRenderer` returns `SDL_Renderer*`
### Exceptions
`getInstance` throws [`ApplicationException`](https://github.com/Isutary/DesignPatterns/wiki/ApplicationException)
### Implementation
* `getInstance` initializes `Application` on first call and returns pointer to it, subsequent calls only return pointer
* `getInstance` throws [`ApplicationException`](https://github.com/Isutary/DesignPatterns/wiki/ApplicationException) if first call doesn't provide both `window` and `render`
### Remarks
* `Application` is initialized in [`initSDL`](https://github.com/Isutary/DesignPatterns/wiki/initSDL)
* `Application` is implemented as singleton