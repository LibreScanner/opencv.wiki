## Package Horus OpenCV

### Clone repository
```
git clone https://github.com/bqlabs/opencv.git
cd opencv
```

### Package tarball
```
git checkout horus
tar -czf ../opencv_2.4.9.1.1.orig.tar.gz --exclude='.git*' .
```

### Generate deb
```
git checkout debian
debuild -S -sa
```

### Upload to launchpad
```
dput -f ppa:jesus-arroyo/opencv-horus ../opencv_2.4.9.1.1_source.changes
```
