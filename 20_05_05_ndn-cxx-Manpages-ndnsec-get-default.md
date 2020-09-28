## ndnsec-get-default

### Synopsis

ndnsec-get-default [-h] [-k|-c] [-i _identity_|-K _key_] [-q]

### Description

특정 항목이 주어지면 **ndnsec-get-default** 는 명령 줄 옵션에 따라 기본 설정을 표시합니다. 기본적으로 **-i** 또는 **-K** 가 지정되지 않은 경우 명령은 기본 ID 또는 기본 ID의 기본 키/인증서를 표시합니다.

### Options

**-k, --default-key**
- 선택한 항목의 기본 키 이름을 표시합니다.

**-c, --default-cert**
- 선택한 엔티티의 기본 인증서 이름을 표시합니다.

**-i <identity>, --identity <identity>**
- ID 의 기본 설정을 표시합니다.

**-K <key>, --key <key>**
- 키의 기본 설정을 표시합니다.

**-q, --quiet**
- 후행 개행 문자 인쇄를 비활성화합니다.

### Example

ID 의 기본 키 이름을 표시합니다:

```
$ ndnsec-get-default -k -i /ndn/test/alice
/ndn/test/alice/ksk-1394129695025
```

ID 의 기본 인증서 이름을 표시합니다:

```
$ ndnsec-get-default -c -i /ndn/test/alice
/ndn/test/KEY/alice/ksk-1394129695025/ID-CERT/%FD%01D%98%9A%F2%3F
```

키의 기본 인증서 이름을 표시합니다:

```
$ ndnsec-get-default -c -K /ndn/test/alice/ksk-1394129695025
/ndn/test/KEY/alice/ksk-1394129695025/ID-CERT/%FD%01D%98%9A%F2%3F
```