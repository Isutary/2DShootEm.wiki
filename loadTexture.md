### Summary
Loads an image from file to `SDL_Texture`.
### Syntax
`SDL_Texture* loadTexture(const char* filename)`
### Parameters
`filename` is name of the image to load
### Return value
Returns texture loaded from `filename`
### Exception
[`SDLLoadTextureException`](https://github.com/Isutary/DesignPatterns/wiki/SDLLoadTextureException)
### Implementation
* `filename` is prefixed with `../data/texture/`