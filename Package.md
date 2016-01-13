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
```
Edit debian/changelog with **trusty**:
```
opencv (2.4.9.1.1) unstable;  ->  opencv (2.4.9.1.1-trusty1) trusty;
```
#### Build deb with orig
```
debuild -S -sa
```
#### Build rest deb without orig
For each serie (**vivid**, **wily**), edit changelog.
```
debuild -S -sd
```

### Upload to launchpad
```
dput -f ppa:jesus-arroyo/horus ../opencv_2.4.9.1.1-trusty1_source.changes
dput -f ppa:jesus-arroyo/horus ../opencv_2.4.9.1.1-vivid1_source.changes
dput -f ppa:jesus-arroyo/horus ../opencv_2.4.9.1.1-wily1_source.changes
```
