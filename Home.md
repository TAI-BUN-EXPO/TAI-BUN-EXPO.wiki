[![Build Status](https://travis-ci.org/TAI-BUN-EXPO/TAI-BUN-EXPO.github.io.svg?branch=master)](https://travis-ci.org/TAI-BUN-EXPO/TAI-BUN-EXPO.github.io)

### 色水
* Kiô: #ff7bac
* Tshenn: #7ac943
* Tsuí-nâ: #3cc4e4
* Nâ: #52bce4
* N̂g: #fcb040
* Kam: #ff931e
* Phú: #202020

### 壓縮
```
src/too$ find . -name '2019*png' -exec convert {} -resize 50% {}.jpg \;
src/SikanPioToo$ find . -name '2019*jpg' -exec convert {} -resize 128x128 {}.se \;
src/SikanPioToo$ rename 's/^(.*).se/se_$1/g' *se

```
