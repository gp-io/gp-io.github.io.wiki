# gp-io.github.io

enter venv with sphinx
```
source venv/bin/activate
```
build
```
cd docs
make html
rm build/html/.buildinfo.bak
```
copy to gh-pages branch clone
```
cp -Rv build/html/_static ../../ghp.gpio.io/
cp -Rv build/html/_sources ../../ghp.gpio.io/
cp -Rv build/html/.buildinfo ../../ghp.gpio.io/
cp -Rv build/html/*.* ../../ghp.gpio.io/
```
