## Install VLC

See [https://www.videolan.org/vlc/download-macosx.ja.html](https://www.videolan.org/vlc/download-macosx.ja.html)

Set VLC.app to folder **/Applications/**

## Prepare libVLC SDK

### copy libvlc to project

```
cd vlc_go_meas
mkdir vlc && cd vlc
mkdir lib
cp -r /Applications/VLC.app/Contents/MacOS/lib lib
mkdir include
cp -r /Applications/VLC.app/Contents/MacOS/include include
mkdir plugin
cp -r /Applications/VLC.app/Contents/MacOS/plugin plugin

install_name_tool -change @rpath/libvlc.dylib vlc/lib/libvlc.dylib lib/libvlc.dylib
install_name_tool -change @rpath/libvlccore.dylib vlc/lib/libvlccore.dylib lib/libvlc.dylib
install_name_tool -change @rpath/libvlccore.dylib vlc/lib/libvlccore.dylib libvlccore.dylib
```

### set ENV

```
export "CGO_LDFLAGS=-L{project-path}/vlc/lib -Wl,-rpath -Wl,vlc/lib"
export "CGO_CFLAGS=-I{project-path}/vlc/include"
```