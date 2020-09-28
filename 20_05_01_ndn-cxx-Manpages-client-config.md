## client.conf

NDN 플랫폼의 시스템 구성은 `client.conf` 에 지정되어 있습니다.

구성 파일 `client.conf` 는 다음 순서로 여러 디렉토리에서 조회됩니다:

- `$HOME/.ndn`: 사용자 별 설정
- `@SYSCONFDIR@/ndn` (`/usr/local/etc/ndn`, `/opt/local/etc/ndn` 또는 기타, 라이브러리 구성 방법에 따라 다름): 시스템 전체 설정
- `/etc/ndn`: 기본 시스템 전체 설정

다음은 현재 ndn-cxx 패키지에 대한 `client.conf` 의 예입니다:

```json
; "transport" specifies Face's default transport connection.
; The value can be a "unix:" or "tcp4:" Face URI.
;
; For example:
;   unix:///var/run/nfd.sock
;   tcp://192.0.2.1
;   tcp4://example.com:6363
;
transport=unix:///var/run/nfd.sock

; "pib" determines which Public Info Base (PIB) should used by default in applications.
; If "pib" is not specified, a platform-dependent default will be used.
; If "pib" is specified, it may have a value of:
;   pib-sqlite3
;
;pib=pib-sqlite3

; "tpm" determines which Trusted Platform Module (TPM) should used by default in applications.
; If "tpm" is not specified, a platform-dependent default will be used.
; If "tpm" is specified, it may have a value of:
;   tpm-osxkeychain (default on macOS)
;   tpm-file (default in operating systems other than macOS)
;
;tpm=tpm-file
```

### NFD

**transport**

로컬 NDN 전달자에 대한 기본 연결을 위한 FaceUri. 여기서는 `unix` 및 `tcp4` FaceUris 만 지정할 수 있습니다.

기본적으로 `unix:///var/run/nfd.sock` 이 사용됩니다.

> Note
>
> 이 값은 `NDN_CLIENT_TRANSPORT` 환경 변수를 사용하여 재정의 할 수 있습니다.

### Key Management

**pib**

TPM 에 저장된 각 개인 키에 대한 공개 키 정보입니다. 이 설정의 형식은 다음과 같습니다.

```
pib=[scheme]:[location]
```

`[scheme]` 에 가능한 값:

- `pib-sqlite3`: SQLite3 스토리지 엔진을 사용한 로컬 PIB 구현 <br> `[location]` 에 가능한 값:
  - SQLite3 데이터베이스가 저장 될 절대 경로
  - 상대 경로 (`config.conf` 에 상대적)
  - 비어 있음: 기본 경로 `$HOME/.ndn` 이 사용됩니다.

`[location]` 이 비어 있으면 후행 `:` 을 생략 할 수 있습니다. 예를들면:

```
pib=pib-sqlite3
```

위치를 변경하지 않고 PIB 체계를 변경하는 것은 **허용되지 않습니다**. 이와 같은 변경이 필요한 경우 전체 백엔드 저장소를 폐기해야합니다. 예를 들어, 기본 위치가 사용되는 경우:

```
rm -rf ~/.ndn/ndnsec-*
```

머신간에 동일한 디렉토리를 공유하는 것은 권장되지 않습니다. NFS 를 통해. 여러 컴퓨터에서 동시에 액세스하면 오류가 발생할 수 있습니다.

> Note
>
> 이 값은 `NDN_CLIENT_PIB` 환경 변수를 사용하여 재정의 할 수 있습니다.

**tpm**

개인 키가 저장되는 TPM (신뢰할 수있는 플랫폼 모듈). 이 설정의 형식은 다음과 같습니다.

```
tpm=[scheme]:[location]
```

`[scheme]` 에 가능한 값:

- `tpm-osx-keychain` (macOS의 기본값) : OS에서 제공하는 액세스 제한을 사용하여 macOS 키 체인에 개인 키를 안전하게 저장합니다.
<br> `[location]`매개 변수는 무시됩니다. </br> <br> macOS 키 체인에 액세스하려면 사용자 상호 작용이 필요할 수 있으므로 데몬 응용 프로그램에서는 작동하지 않을 수 있습니다. </br>
- `tpm-file` (다른 모든 플랫폼의 기본값): 개인 키의 파일 기반 저장소입니다. <br> `[location]` 에 가능한 값: </br>
  - 개인/공개 키 파일을 저장할 디렉토리의 절대 경로 (`0700` 권한으로 암호화되지 않음)
  - 상대 경로 (`config.conf` 에 상대적)
  -비어 있음: 기본 경로 `$HOME/.ndn/ndnsec-tpm-file` 이 사용됩니다.

`[location]` 이 비어 있으면 후행 `:` 을 생략 할 수 있습니다. 예를들면:

```
tpm=tpm-file
```

**"tpm" 설정 변경은 "pib" 설정과 함께 만 가능합니다. 그렇지 않으면 PIB/TPM 액세스 중에 오류가 생성됩니다.**

머신간에 동일한 디렉토리를 공유하는 것은 권장되지 않습니다 (예: NFS를 통해). 여러 컴퓨터에서 동시에 액세스하면 오류가 발생할 수 있습니다.

> Note
>
> 이 값은`NDN_CLIENT_TPM` 환경 변수를 사용하여 재정의 할 수 있습니다.