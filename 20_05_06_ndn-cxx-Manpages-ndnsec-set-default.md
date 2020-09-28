## ndnsec-set-default

### Synopsis

ndnsec-set-default [-h] [-k|-c] _name_

### Description

**ndnsec-set-default** 를 사용하면 기본 보안 설정을 변경할 수 있습니다.

옵션이 없으면 이름 (ID 이름이어야 함) 이 현재 사용자의 기본 ID 로 설정됩니다.

### Options

**-k, --default-key**
- 키 이름이어야하는 _name_ 을 해당 ID 의 기본 키로 설정합니다.

**-c, --default-cert**
- 인증서 이름이어야 하는 _name_ 을 해당 키의 기본 인증서로 설정합니다.

### Example

키의 기본 인증서를 설정합니다.

```
$ ndnsec-set-default -c /ndn/test/KEY/alice/ksk-1394129695025/ID-CERT/%FD%01D%98%9A%F2%3F
```

ID의 기본 키를 설정합니다.

```
$ ndnsec-set-default -k /ndn/test/alice/ksk-1394129695025
```

사용자의 기본 ID를 설정합니다.

```
$ ndnsec-set-default /ndn/test/alice
```