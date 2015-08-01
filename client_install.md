클라이언트 개발도구 설치
============

설치할것 정리(나중을 위해)

Ubuntu 14.04 기준

-----------------
nodejs 설치
-----------------
```
sudo apt-get install nodejs node nodejs-legacy npm
```

------------------
cordova 설치
------------------

```
sudo npm install -g cordova
sudo npm install -g ionic
```

-----------------------
android sdk 설치
-----------------------

안드로이드 SDK 설치를 위해 https://developer.android.com/sdk/installing/index.html 에서 android sdk standalone 리눅스용 최신버전 다운로드

```
wget http://dl.google.com/android/android-sdk_r24.3.3-linux.tgz
tar zxvf android-sdk_r24.3.3-linux.tgz
sudo mv android-sdk-linux/ /usr/local/
```

-------------
경로 설정
-------------

아래 설정을 .bashrc 맨 아래 추가 혹은
전체 계정에 적용하려면

```
export ANDROID_HOME=/usr/local/android-sdk-linux
export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```

---------------------------
android sdk update
---------------------------

아래 명령은 모든 API 버전을 설치함
필요한 것만 선택하는 옵션은 찾아봐야함

```
android update sdk --no-ui --all
```

----------------------------------------------
안드로이드 sdk 명령어 참고자료
----------------------------------------------

https://spring.io/guides/gs/android/
http://stackoverflow.com/questions/17963508/how-to-install-android-sdk-build-tools-on-the-command-line
