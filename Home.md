# BoB9 - Connect6 Library Documentation

Connect6 repository는 다음과 같이 이루어져 있다.

+ client
+ server
+ connect6_protocol

이 중 server는 Ubuntu Linux (18.04) 이상, C언어로 제작되었다. 그리고 connect6_protocol은 여러분들이 다양한 환경 (윈도우, 리눅스)과 컴파일러(Visual Studio, GCC)에서 라이브러리 (.dll/.so 등) 로 활용할 수 있도록 CMake를 탑재하였으며 C++로 제작되었다.

이 wiki 페이지는 CMake에 익숙하지 않은 분들을 위해 connect6_protocol을 컴파일하는 과정에 대해 설명하는 페이지이다.

## connect6_protocol 컴파일 방법

connect6_protocol에 들어가보면 CMakeList.txt가 있을 것이다. 이 파일은 CMake에 있어서 어떤 식으로 컴파일될 것인지 기술해놓은 스크립트라고 할 수 있다.

CMake는 윈도우의 경우 Visual Studio Command Prompt에 탑재되어 있을 것이며 (없으면 Visual Studio Installer에서 별도로 설치가 필요함)

리눅스의 경우 cmake를 `sudo apt install cmake`를 하는 등 패키지를 설치하는 것이 가장 좋다. 혹은 https://cmake.org/ 에서 소스코드를 다운받아 컴파일해도 된다.

Visual Studio Command Prompt는 시작 - Visual Studio (버전) - Developer Command Prompt for VS (버전)을 통해 콘솔을 실행시킬 수 있다.

cmake가 준비되었다면, 아래와 같은 명령어로 컴파일할 수 있다. (윈도우/리눅스 동일)

```
cd connect6_protocol
cmake .
```

cmake 실행이 완료됐다면, 윈도우는 sln 및 vcxproj와 같은 Visual Studio Project 파일이 생성되었을 것이며, 리눅스는 각종 CMakeFiles와 함께 Makefile이 생성되었을 것이다.

이 때 윈도우는 Visual Studio를 실행시켜서 sln을 open해서 컴파일하면 되고, (DLL 파일이 생성될 것임)

리눅스는 `make`를 통해서 라이브러리 파일을 생성할 수 있다. (libconnect6_protocol.so 파일)

## Qt에 include하는 방법

만약에 클라이언트를 Qt (C++)로 구현하고 있다면, 다음 링크를 참조해서 External import를 실행하면 된다.

경로는 libconnect6_protocol.so.0.1 혹은 connect6_protocol.dll이 있는 경로를 선택하면 된다.

https://doc.qt.io/qtcreator/creator-project-qmake-libraries.html