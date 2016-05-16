## Package Horus OpenCV

### Clone repository
```
git clone https://github.com/bqlabs/opencv.git
cd opencv
```

### Set version to env
```
export VERSION=2.4.13.0.1
```

### Package tarball
```
git checkout horus
tar -czf ../opencv_${VERSION}.orig.tar.gz --exclude='.git*' .
```

### Generate deb
```
git checkout debian
```
Edit debian/changelog with **trusty**:
```
vi debian/changelog
```

`opencv ($VERSION) unstable;  ->  opencv ($VERSION-trusty1) trusty;`

##### Build deb with orig
```
debuild -S -sa
```
##### Build rest deb without orig
For each serie (**vivid**, **wily**, **xenial**), edit changelog and
```
debuild -S -sd
```

### Upload to launchpad
```
export RELEASES="trusty vivid wily"
for RELEASE in $RELEASES
do
  dput -f ppa:bqlabs/horus ../opencv_${VERSION}-${RELEASE}1_source.changes
done
```
