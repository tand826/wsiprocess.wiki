## Q. get_thumbnail returns just the top half of the image.
- A. older version of pixman was reported to caused the problem ([issue](https://github.com/openslide/openslide/issues/291)). Please try to upgrade libpixman.
```bash
wget https://www.cairographics.org/releases/pixman-0.40.0.tar.gz
tar xvfz pixman-0.40.0.tar.gz
rm pixman-0.40.0.tar.gz
cd pixman-0.40.0
mkdir build &&
cd build &&

meson --prefix=/usr --buildtype=release &&
ninja
ninja install
```