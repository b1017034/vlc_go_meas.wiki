## Install VLC

See [https://www.videolan.org/vlc/download-macosx.ja.html](https://www.videolan.org/vlc/download-macosx.ja.html)

Move VLC.app to folder **/Applications/**

## ENV

```
export CGO_LDFLAGS="-L/Applications/VLC.app/Contents/MacOS/lib -Wl,-rpath,/Applications/VLC.app/Contents/MacOS/lib"
export CGO_CFLAGS="-I/Applications/VLC.app/Contents/MacOS/include -O0 -g -Wall"
export VLC_PLUGIN_PATH="/Applications/VLC.app/Contents/MacOS/plugins"
```

## Versions

* Go lang: 1.14
* VLC: 3.0.6
* libvlc-go: v3.0.6 