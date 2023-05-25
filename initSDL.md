### Summary
Initializes `SDL`, creates `SDL_Window` and `SDL_Renderer`, initializes `IMG`, and initializes an instance of [`Application`](https://github.com/Isutary/DesignPatterns/wiki/Application) with `SDL_Window` and `SDL_Renderer`.
### Syntax
`void initSDL()`
### Parameters
`void`
### Return value
`void`
### Exceptions
* [`SDLInitException`](https://github.com/Isutary/DesignPatterns/wiki/SDLInitException)
* [`SDLCreateWindowException`](https://github.com/Isutary/DesignPatterns/wiki/SDLCreateWindowException)
* [`SDLCreateRendererException`](https://github.com/Isutary/DesignPatterns/wiki/SDLCreateRendererException)
### Implementation
* `SDL_Init` is initialized for `SDL_INIT_VIDEO`
* `SDL_Window` is created based on settings in `defs.h`
* `SDL_Renderer` is created with `SDL_RENDERER_ACCELERATED` flag
* `IMG_Init` is initialized for `IMG_INIT_PNG`
### Remarks
* `initSDL` needs be called before anything else
* Subsequent calls to `initSDL` will be ignored
* [`Application`](https://github.com/Isutary/DesignPatterns/wiki/Application) is instantiated with newly created `SDL_Window` and `SDL_Renderer`
* `SDL_Window` can be access through [`Application::getWindow`](https://github.com/Isutary/DesignPatterns/wiki/Application)
* `SDL_Renderer` can be access through [`Application::getRenderer`](https://github.com/Isutary/DesignPatterns/wiki/Application)