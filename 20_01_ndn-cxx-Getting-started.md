## Getting started with ndn-cxx

### Supported platforms

ndn-cxx 는 지속적인 통합을 사용하며 다음 플랫폼에서 테스트 되었습니다.

- Ubuntu 16.04 (amd64, armhf, i386)
- Ubuntu 18.04 (amd64)
- Ubuntu 19.10 (amd64)
- macOS 10.13
- macOS 10.14
- macOS 10.15
- CentOS 7 (with gcc 7 and boost 1.58.0)

ndn-cxx 는 공식적으로 지원되지는 않지만 다음 플랫폼에서 작동하는 것으로 알려져 있습니다.

- Debian >= 9
- Fedora >= 24
- Gentoo Linux
- Raspbian >= 2017-08-16
- FreeBSD 11.2

### Prerequisites

#### Required:

- GCC >= 5.3, or clang >= 3.6
- `python2` >= 2.7, or `python3` >= 3.4
- Boost libraries >= 1.58
- `pkg-config`
- SQLite 3.x
- OpenSSL >= 1.0.2
- Apple Security framework (on macOS only)

다음은 컴파일러, 필요한 모든 개발 도구 및 라이브러리, ndn-cxx 전제 조건을 설치하기위한 각 플랫폼에 대한 세부 단계입니다.

- macOS
  - App Store 또는 최소한 명령 줄 도구 (`xcode-select --install`)에서 Xcode를 설치합니다.
  - Homebrew 를 사용하는 경우 (권장) 터미널에 다음을 입력하십시오.

```
brew install boost openssl pkg-config
```

> Note
>
> Homebrew 로 종속성을 설치 한 후 주요 OS 업그레이드를 수행하는 경우 모든 패키지를 다시 설치해야합니다.

- Ubuntu
  - 터미널에 다음을 입력하십시오.

```
sudo apt install build-essential libboost-all-dev libssl-dev libsqlite3-dev pkg-config python-minimal
```

- Fedora
  - 터미널에 다음을 입력하십시오.

```
sudo yum install gcc-g++ sqlite-devel boost-devel openssl-devel
```

- FreeBSD
  - 터미널에 다음을 입력하십시오.

```
sudo pkg install python pkgconf sqlite3 boost-libs
```

#### Optional:

자습서, 맨 페이지 및 API 문서를 빌드하려면 다음 종속성을 설치해야합니다.

- `doxygen`
- `graphviz`
- `python-sphinx`
- `sphinxcontrib-doxylink`

다음은 이러한 필수 구성 요소를 설치하기위한 공통 플랫폼의 단계를 나열합니다.

- Homebrew 및 pip 가 있는 macOS:

```
brew install doxygen graphviz
sudo pip install sphinx sphinxcontrib-doxylink
```

- Ubuntu 에서:

```
sudo apt install doxygen graphviz python3-pip
sudo pip3 install sphinx sphinxcontrib-doxylink
```

- Fedora 에서:

```
sudo yum install doxygen graphviz python-sphinx
sudo pip install sphinxcontrib-doxylink
```

- FreeBSD 에서:

```
sudo pkg install doxygen graphviz py27-sphinx
```

### Build

> Note
>
> 다음은 ndn-cxx (릴리스 모드)의 일반 빌드에 대한 지침입니다. ndn-cxx 코드 자체 개발을 수행하려면 아래 "개발 빌드" 를 참조하십시오.

터미널에서 빌드하려면 디렉토리를 ndn-cxx 루트로 변경 한 후 다음을 입력하십시오.

```
./waf configure
./waf
sudo ./waf install
```

기본적으로 ndn-cxx 라이브러리의 공유 버전만 빌드됩니다. 정적 라이브러리를 빌드하려면 `./waf configure` 명령에 `--enable-static option` 을 사용합니다.

```
./waf configure --enable-static
```

공유 라이브러리 빌드를 비활성화하고 정적 라이브러리만 빌드하려면 `--disable-shared` 옵션을 사용합니다. 하나 이상의 라이브러리 버전을 활성화해야합니다.

```
./waf configure --enable-static --disable-shared
```

공유 라이브러리가 설치된 후 Linux 에서도 다음을 실행해야 합니다.

```
sudo ldconfig
```

> Note
>
> 라이브러리가 비표준 경로에 설치된 경우 (일반: `/usr/lib` 또는 `/usr/local/lib` 가 아님; Fedora를 포함한 일부 Linux 배포판: `/usr/lib` 가 아님), 추가 조치가 필요할 수 있습니다.
> `sudo ldconfig` 를 실행하기 전에 `/etc/ld.so.conf` (또는 `/etc/ld.so.conf.d`)에 설치 경로를 추가해야합니다. 예를 들면:

```
echo /usr/local/lib | sudo tee /etc/ld.so.conf.d/ndn-cxx.conf
```

> 또는 `LD_LIBRARY_PATH` 환경 변수가 공유 라이브러리의 설치 디렉토리를 가리 키도록 설정할 수 있습니다.

```
export LD_LIBRARY_PATH=/usr/local/lib
```

- `./waf install` 명령은 다음 파일을 설치합니다.
- `<LIBPATH>/libndn-cxx.a` : 정적 NDN C ++ 라이브러리 (활성화 된 경우).
- `<LIBPATH>/libndn-cxx.so`, `<LIBPATH>/libndn-cxx.so.<VERSION>` (Linux), `<LIBPATH>/libndn-cxx.dylib`, `<LIBPATH>/libndn-cxx.<VERSION>.dylib` (macOS): 공유 NDN C ++ 라이브러리 (활성화 된 경우).
- `<LIBPATH>/pkgconfig/libndn-cxx.pc`: 라이브러리에 대해 빌드하는 데 필요한 모든 플래그를 저장하는 pkgconfig 파일. 예를 들어 pkg-config 또는 pkgconf 패키지가 설치되어 있고 `PKG_CONFIG_PATH` 가 제대로 구성되어 있으면 (또는 `<LIBPATH>/pkgconfig` 가 기본 경로 임) `pkgconfig --libs --clflags libndn-cxx` 는 필요한 모든 항목을 반환합니다. 라이브러리에 대한 컴파일 및 링크 플래그.
- `<BINPATH>/ndnsec`: NDN 키 및 인증서를 관리하는 도구입니다.
- `<BINPATH>/ ndnsec- *`: `ndnsec` 도구의 편의 별칭입니다.

테스트 (`./waf configure --with-tests`)로 구성된 경우 위의 명령도 다음을 생성합니다.

- `build/unit-tests`: 라이브러리의 단위 테스트 바이너리입니다.

효율적인 컴파일을 위해서는 CPU 코어 당 1.5GB 의 사용 가능한 메모리가 필요합니다. CPU 코어 당 사용 가능한 메모리가 1.5GB 미만인 멀티 코어 시스템에서는 `./waf -jN` 과 병렬로 컴파일되는 객체를 제한합니다. 여기서 N 은 사용 가능한 메모리 양을 1.5GB로 나눈 값입니다 (예: 1.5GB 메모리의 경우 `./waf -j1`), 일반적으로 메모리 스 래싱을 피하고 컴파일 속도가 빨라집니다.

### Build with examples

기본적으로 `examples/` 의 예제는 빌드되지 않습니다. 이를 활성화하려면 `--with-examples` 구성 옵션을 사용하십시오.

```
./waf configure --with-examples
./waf
sudo ./waf install
sudo ldconfig # (on Linux only)
```

예제를 실행하려면:

```
# trivial producer app
./build/examples/producer

# trivial consumer app
./build/examples/consumer

# trivial consumer app with timers
./build/examples/consumer-with-timer
```

샘플 애플리케이션을 테스트하려면 `examples/` 폴더에 `.cpp` 파일을 생성하면 다음 `./waf` 에서 컴파일됩니다. 예를 들면:

```
cp examples/consumer.cpp examples/my-new-consumer-app.cpp
./waf
sudo ./waf install
sudo ldconfig # (on Linux only)
./build/examples/my-new-consumer-app
```

#### Debug symbols

기본 컴파일러 플래그를 사용하면 디버그 기호를 바이너리에 포함 할 수 있습니다 (예: `./waf configure` 의 경우 `-g` 플래그, `./waf configure --debug` 의 경우 `-g3`). 이렇게하면 응용 프로그램이 충돌하는 경우 더 의미있는 디버깅 정보가 잠재적으로 허용됩니다.

기본 빌드 플래그는 쉽게 재정의 할 수 있습니다.

```
CXXFLAGS="-O2" ./waf configure --prefix=/usr --sysconfdir=/etc
./waf
sudo ./waf install
```

### Documentation

ndn-cxx 자습서 및 API 문서는 다음 명령을 사용하여 빌드 할 수 있습니다.

```
# Full set of documentation (tutorials + API) in build/docs
./waf docs

# Only tutorials in `build/docs`
./waf sphinx

# Only API docs in `build/docs/doxygen`
./waf doxygen
```

맨 페이지는`./waf configure` 단계에서 `python-sphinx` 모듈이 감지되는 경우 일반 빌드 프로세스 (예: `./waf` 및 `./waf install`) 중에 자동으로 생성 및 설치됩니다. `./waf configure` 단계에서 `python-sphinx` 모듈이 감지 된 경우. 기본적으로 맨 페이지는 `${PREFIX}/share/man` 에 설치됩니다 (여기서 `PREFIX` 의 기본값은 `/usr/local` 입니다). 이 위치는 `--prefix`, `--datarootdir` 또는 `--mandir` 옵션을 사용하여`./waf configure` 단계에서 변경할 수 있습니다.

자세한 내용은 `./waf --help` 를 참조하세요.

### Development build

다음은 개발 빌드를 위해 제안되는 구성 명령입니다.

```
./waf configure --debug --with-tests
./waf
sudo ./waf install
sudo ldconfig # (on Linux only)
```

개발 빌드에서 대부분의 컴파일러 최적화는 기본적으로 비활성화되어 있으며 모든 경고는 오류로 처리됩니다. 기본 동작은 `./waf configure` 를 실행하기 전에 `CXXFLAGS` 환경 변수를 설정하여 재정의 할 수 있습니다.

```
CXXFLAGS="-O1 -g3" ./waf configure --debug --with-tests
...
```

### Customizing the compiler

ndn-cxx 빌드를 위한 사용자 지정 C++ 컴파일러를 선택하려면 컴파일러 바이너리를 가리 키도록 CXX 환경 변수를 설정합니다. 예를 들어 Linux 에서 clang 으로 빌드하려면 다음을 사용합니다.

```
CXX=clang++ ./waf configure
```