## ndn-log

ndn-cxx 로깅 기능은 NDN 라이브러리 및 애플리케이션의 내부 상태를 노출하므로 사용자는 ndn::Face 내부의 Interest 전달, 보안 프레임 워크의 데이터 및 Interest 검증, ChronoSync 내부의 Interest 처리 동기화 및 복구와 같은 내부 상호 작용을 조사 할 수 있습니다. 런타임 동안 사용자는 라이브러리 및 응용 프로그램 개발자가 미리 구성한 로깅 모듈 집합에서 수신 할 메시지 유형을 지정할 수 있습니다.

### Environment Variable

ndn-cxx 로깅 기능을 제어하는 한 가지 방법은 환경 변수 `NDN_LOG` 를 사용하는 것입니다. 이 변수를 사용하여 사용 가능한 로깅 모듈에 대한 로그 수준을 설정할 수 있습니다. 서로 다른 라이브러리 및 애플리케이션 내의 로깅 모듈에는 일반적으로 환경 변수를 설정할 때 지정할 수있는 구별되는 prefix (`ndn.`, `sync.`, `etc.`)가 있습니다. 와일드 카드를 사용하여 모든 모듈 (`*` 만) 또는 선택한 prefix 아래의 모든 모듈 (예: `ndn. *`)에 대한 로깅을 활성화 할 수 있습니다.

ndn-cxx 로깅 기능은 로그 메시지를 심각도 수준으로 분류하여 기록되는 로그 메시지 유형을 관리하는 메커니즘을 제공합니다. 다음은 사용 가능한 로그 수준입니다.

**Log Levels:**

```
TRACE
DEBUG
INFO
WARN
ERROR
FATAL
```

메시지의 심각도 수준에 따라 로그 작성 여부가 결정됩니다. 예를들어 애플리케이션이 로그 심각도 수준을 DEBUG 로 설정하면 DEBUG 로 표시된 모든 메시지 또는 해당 수준 이하의 메시지가 기록됩니다. 치명적 수준의 로그는 항상 기록됩니다.

NDN_LOG 를 설정하려면 사용자가 원하는 만큼 prefix 와 해당 로그 수준이 있는 다음 구문이 필요합니다.

```
export NDN_LOG="<prefix1>=<loglevel1>:<prefix2>=<loglevel2>"
```

**Examples:**

```
export NDN_LOG="ndn.*=DEBUG"
export NDN_LOG="ndn.UnixTransport=INFO"
export NDN_LOG="sync.Logic=ERROR"
export NDN_LOG="*=DEBUG:ndn.UnixTransport=INFO:sync.Logic=ERROR"
```

**Note:**

더 짧은 (일반) prefix 는 더 긴 (특정) prefix 앞에 배치해야합니다. 그렇지 않으면 특정 prefix 의 로그 수준을 덮어 씁니다. 예를들어, _export NDN_LOG="ndn.UnixTransport=TRACE:ndn.*=ERROR:*=INFO"_ 는 모든 모듈을 INFO 로 설정합니다. 원하는 효과를 위해 _export NDN_LOG="*=INFO:ndn.*=ERROR:ndn.UnixTransport=TRACE"_ 로 작성되어야 합니다.

**Note**

sudo 로 환경 변수를 설정하려면 응용 프로그램이 동일한 명령으로 실행되어야 합니다.

```
Correct:

    sudo env NDN_LOG=logLevel ./ndn-application

    sudo -s
    export NDN_LOG=logLevel
    ./ndn-application

Incorrect:

    sudo export NDN_LOG=logLevel
    sudo ./ndn-application

    NDN_LOG=logLevel sudo ./ndn-application
```