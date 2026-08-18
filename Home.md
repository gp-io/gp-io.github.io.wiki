# gp-io.github.io

assume working folders
```
$ tree -d -L 1
.
├── ghp.gpio.io
├── gpio.io
└── venv
```

enter venv with sphinx
```
source venv/bin/activate
```
build
```
cd gpio.io/docs
make html
```
copy to gh-pages branch clone
```
cp -Rv build/html/_static ../../ghp.gpio.io/
cp -Rv build/html/_sources ../../ghp.gpio.io/
cp -Rv build/html/.buildinfo ../../ghp.gpio.io/
cp -Rv build/html/*.* ../../ghp.gpio.io/
```
