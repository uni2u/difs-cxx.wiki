## ndnsec-key-gen

### Synopsis

ndnsec-key-gen [-h] [-n] [-t _type_] [-k _keyidtype_] _identity_

### Description

**ndnsec-key-gen** 은 지정된 ID 에 대한 키 쌍을 생성하고 생성 된 공개 키를 ID 의 기본 키로 설정합니다.

**ndnsec-key-gen** 은 생성 된 키에 대한 서명 요청도 생성합니다. 서명 요청은 base64 인코딩으로 표준 출력에 기록됩니다.

기본적으로 ID 도 사용자의 기본 ID 로 설정됩니다.

### Options

**-n, --not-default**

ID를 사용자의 기본 ID로 설정하지 마십시오.

다른 identity/key/certificate 가없는 경우이 옵션에 관계없이 해당 ID가 기본값이됩니다.

**-t <type>, --type <type>**

생성 할 키 유형입니다. RSA의 경우 "r"(기본값), ECDSA의 경우 "e"

**-k <keyidtype>, --keyid-type <keyidtype>**

생성 된 키의 KeyId 유형입니다. 64 비트 난수 (기본값)의 경우 "r", 공개 키의 SHA256의 경우 "h"

### Example

```
$ ndnsec-key-gen /ndn/test/david
Bv0DAAc9CANuZG4IBHRlc3QIBWRhdmlkCANLRVkIEWtzay0xMzk2OTEzMDU4MTk2
CAdJRC1DRVJUCAgAAAFFPoG0ohQDGAECFf0BeDCCAXQwIhgPMjAxNDA0MDcyMzI0
MThaGA8yMDM0MDQwMjIzMjQxOFowKjAoBgNVBCkTIS9uZG4vdGVzdC9kYXZpZC9r
c2stMTM5NjkxMzA1ODE5NjCCASAwDQYJKoZIhvcNAQEBBQADggENADCCAQgCggEB
ALS6udLacpydecxMRIfZeo74fxzpsITqaa/4UxD2FJ9lU4dtfiSSIOaRwAB/w0K/
AauQRq3Q1AiEocUsW2h8LmtcuF4Cj9TGAUD/1s3CISMwf9zwQ3ZhNIzN0IOsrpPA
TsHrbdwtOxrcFvXX4GnMLWgtvcSB52Cn68h/4AUiA1CG9/DOyCyA4EHiIkHBxh6B
TvAmw7SmNjr1ZBTYMaMAEV5/oLZCHzHRO+2fKdEttaWH3bz7iKVVS8u5ZxXcBs8g
ot55m7Xf6/TUk3qQXM1kM8wW04U+8n3jch1i7tD2T3c/OFKTT7AWndwcfbU99Z6C
FZ7fMsgRHxFNY8hCFZJvFFUCAREWOhsBARw1BzMIA25kbggEdGVzdAgFZGF2aWQI
A0tFWQgRa3NrLTEzOTY5MTMwNTgxOTYIB0lELUNFUlQX/QEAW2yfF8JTgu5okR+n
dRlXc3UR/b1REegrpQb3xVzs7fYiiHwFYzQE9RzOuGh/9GSMvQcfejsPw021tJnj
oxNx6spGTOK5Bc0QZGeC6YyNoVSaJr9Obc5Uh8eRqxw76r0pCUHP+l38UgUGeBg/
aHurtcu5zK0zFYX++SAfUGLUZlG4CqKBUNZC+6w9OGUXlcW411zMzfqQ7V9Gxg+p
1IMNJQ6trTFdIwT/4YWHsxR+16r2TRWCNHtJey2GEG84YoqRh8y37jnu7oPhAtTN
TgG9O7O39dZLiFg+UP3LpW1LY64fJXsNfZQmnZWcNo5lX6MXfeiPxWFjOQqnno82
1hgqgA==
```