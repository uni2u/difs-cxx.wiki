## ndnsec-cert-install

### Synopsis

ndnsec-cert-install [-h] [-I|-K|-N] _file_

### Description

**ndnsec-cert-install** 을 사용하면 **PIB (Public Information Base)** 로 인증서를 가져올 수 있습니다. 기본적으로 설치된 인증서는 해당 ID 에 대한 기본 인증서로 설정되고 해당 ID 는 사용자의 기본 ID 로 설정됩니다.

_file_ 은 파일 시스템 경로이거나 설치할 인증서가 포함 된 파일의 HTTP URL 일 수 있습니다. _file_ 이 "-" 이면 표준 입력에서 인증서를 읽습니다.

### Options

**-I, --identity-default**
- 인증서를 해당 ID 의 기본 인증서로 설정하되 사용자의 기본 ID 를 변경하지 마십시오.

**-K, --key-default**
- 인증서를 해당 키에 대한 기본 인증서로 설정하되 ID 의 기본 키 또는 사용자의 기본 ID 를 변경하지 마십시오.

**-N, --no-default**
- 인증서를 설치하되 기본 설정은 변경하지 마십시오.

### Example

인증서를 설치하고 기본 인증서로 설정합니다.

```
$ ndnsec-cert-install cert_file.cert
```

HTTP를 통해 인증서를 설치하고 기본 인증서로 설정합니다.

```
$ ndnsec-install-cert "http://ndncert.domain.com/cert/get/my-certificate.ndncert"
```

인증서를 설치하지만 기본 설정은 변경하지 마십시오.

```
$ ndnsec-cert-install -N cert_file.cert
```