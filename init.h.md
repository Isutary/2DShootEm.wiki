## initSDL
Initializes `SDL`, creates `SDL_Window` and `SDL_Renderer`, initializes `IMG`, and creates an instance of `Application` and assigns it `SDL_Window` and `SDL_Renderer`.
### Syntax
`void initSDL(void)`
### Parameters
`void`
### Return value
`void`
### Exceptions
`SDLException`
### Implementation
* `SDL_Init` is initialized for `SDL_INIT_VIDEO`
* `SDL_Window` is created based on settings in `defs.h`
* `SDL_Renderer` is created with `SDL_RENDERER_ACCELERATED` flag
* `IMG_Init` is initialized for `IMG_INIT_PNG`
### Remarks
* `initSDL` needs be called before any other function
* Subsequent calls to `initSDL` will be ignored
* `Application` is instantiated with newly created `SDL_Window` and `SDL_Renderer`
* `SDL_Window*` can be access through `Application::getWindow(void)`
* `SDL_Renderer*` can be access through `Application::getRenderer(void)`

