# System Setup
```console
sudo emerge --ask media-libs/vulkan-loader dev-util/vulkan-tools
sudo emerge --ask media-libs/openal
# Optional
sudo emerge --ask dev-games/physfs media-libs/glfw
```

# Building
```console
mkdir Build && cd Build
cmake .. -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
make all
```