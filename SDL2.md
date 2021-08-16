* [SDL2](https://www.libsdl.org/download-2.0.php) [[API by Category](http://wiki.libsdl.org/APIByCategory)]  
* [SDL2_image](https://www.libsdl.org/projects/SDL_image/)  
* [SDL2_gfx](https://www.ferzkopp.net/Software/SDL2_gfx/Docs/html/index.html)  
* [Lazy Foo' SDL2 Tutorials](https://lazyfoo.net/tutorials/SDL/index.php)  
* [SDL2 Lessons](https://thenumbat.github.io/cpp-course/index.html#sdl)  

```
cl shell32.lib SDL2.lib SDL2main.lib SDL2_image.lib ^
  /IC:\path\to\SDL2\include ^
  /IC:\path\to\sdl2_image\include ^
  main.c ^
  /link /subsystem:windows ^
  /LIBPATH:C:\path\to\SDL2\lib\x86 ^
  /LIBPATH:c:\path\to\sdl2_image\lib\x86
```