# about all versions

## building

would be nice to have a single build mechanism for all versions, ie a single Makefile

## r3 code in r3vm repo

(?) should the /r3/* contents be shared with what is in r3d4? Can github express this, ie take a folder
in one repo and make it available in another repo?

### FNAME/FDIR?

both words use internal knowledge of the struct dirent (order and sizes of elements).
Should they be replaced by new r3 words?

# Raspberry Pi

Commenting out _|MAP_32BIT_ in the mmap call, is that causing issues?
It's the main difference with the Linux version.

# emscripten

## screen
About the screen. The r3 code defines SCRW, SCRH. The aspect ratio can be different from the browser window dimensions.
How does one stretch (SCRW, SCRH) to fit the browser window correctly?

To stretch the window (but without taking into account the aspect ratio) one can add this to the CSS in the html file.

```
#canvas {
    position: absolute;
    top: 0px;
    left: 0px;
    margin: 0px;
    width: 100%;
    height: 100%;
    overflow: hidden;
    display: block;
}
```

## buttons

It would be nice to have buttons for games so that they are playable on phone/tablet.

# MacOS version?

