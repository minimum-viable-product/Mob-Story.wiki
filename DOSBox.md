# DOSBox
### Options
`Start` -> `All Programs` -> `DOSBox-0.XY-Z` -> `DOSBox 0.XY-Z Options`

_For a better experience consider the following settings..._
```
[sdl]
fullresolution=desktop
windowresolution=1280x720

[dosbox]
machine=vesa_oldvbe

[render]
aspect=true

[autoexec]
mount c c:\path\to\your\dos\stuff
mount s c:\path\to\your\source\tree
PATH=%PATH%;c:\qbasic;c:\dos;c:\batch;c:\pkzip;c:\a86;c:\pacific\bin;c:\csdpmi
c:
```

***

### Special Keys
- `ALT`+`ENTER`  Toggle fullscreen
- `CTRL`+`F4`  Refresh folder listings
- `CTRL`+`F10` Toggle mouse capture (`ALT`+`TAB` will also release mouse)