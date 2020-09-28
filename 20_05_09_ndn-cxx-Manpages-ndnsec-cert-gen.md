## ndnsec-cert-gen

### Synopsis

ndnsec-cert-gen [-h] [-S _timestamp_] [-E _timestamp_] [-I _info_]... [-s _signer_] [-i _issuer_] _file_

### Description

**ndnsec-cert-gen** 은 서명 요청을 입력으로 받아 서명 요청의 키에 대한 ID 인증서를 발급합니다. 서명 요청은 **ndnsec-key-gen** 으로 생성 할 수 있으며 **ndnsec-sign-req** 를 사용하여 다시 생성 할 수 있습니다.

기본적으로 기본 키는 발급 된 인증서에 서명하는 데 사용됩니다.

_file_ 은 서명 요청을 포함하는 파일의 이름입니다. 파일이 "-" 이면 표준 입력에서 서명 요청을 읽습니다.

생성 된 인증서는 base64 인코딩으로 표준 출력에 기록됩니다.

### Options

**-S <timestamp>, --not-before <timestamp>**

"YYYYMMDDhhmmss" 형식의 인증서가 유효한 날짜 및 시간입니다. 기본값은 지금입니다.

**-E <timestamp>, --not-after <timestamp>**

인증서가 만료되는 날짜 및 시간 ("YYYYMMDDhhmmss" 형식). 기본값은 **– not-before** 타임 스탬프 이후 365 일 입니다.

**-I <info>, --info <info>**

발급 된 인증서에 포함될 기타 정보. 예를들면:

```
-I "affiliation Some Organization" -I "homepage http://home.page/"
```

**-s <signer>, --sign-id <signer>**

신원 서명. 서명자의 기본 key/certificate 는 요청 된 인증서에 서명하는 데 사용됩니다. 이 옵션을 지정하지 않으면 시스템 기본 ID가 사용됩니다.

**-i <issuer>, --issuer-id <issuer>**

발급 된 인증서 이름에 포함 할 발급자의 ID입니다. 기본값은 "NA" 입니다.

### Example

```
$ ndnsec-cert-gen -S 20140401000000 -E 20150331235959 -N "David"
-I "2.5.4.10 'Some Organization'" -s /ndn/test request.cert
Bv0C9wc9CANuZG4IBHRlc3QIA0tFWQgFZGF2aWQIEWtzay0xMzk2OTEzMDU4MTk2
CAdJRC1DRVJUCAgAAAFFPp2g3hQDGAECFf0BdjCCAXIwIhgPMjAxNDA0MDEwMDAw
MDBaGA8yMDE1MDMzMTIzNTk1OVowKDAMBgNVBCkTBURhdmlkMBgGA1UEChMRU29t
ZSBPcmdhbml6YXRpb24wggEgMA0GCSqGSIb3DQEBAQUAA4IBDQAwggEIAoIBAQC0
urnS2nKcnXnMTESH2XqO+H8c6bCE6mmv+FMQ9hSfZVOHbX4kkiDmkcAAf8NCvwGr
kEat0NQIhKHFLFtofC5rXLheAo/UxgFA/9bNwiEjMH/c8EN2YTSMzdCDrK6TwE7B
623cLTsa3Bb11+BpzC1oLb3Egedgp+vIf+AFIgNQhvfwzsgsgOBB4iJBwcYegU7w
JsO0pjY69WQU2DGjABFef6C2Qh8x0TvtnynRLbWlh928+4ilVUvLuWcV3AbPIKLe
eZu13+v01JN6kFzNZDPMFtOFPvJ943IdYu7Q9k93PzhSk0+wFp3cHH21PfWeghWe
3zLIER8RTWPIQhWSbxRVAgERFjMbAQEcLgcsCANuZG4IA0tFWQgEdGVzdAgRa3Nr
LTEzOTQxMjk2OTQ3ODgIB0lELUNFUlQX/QEABUGcl7U+F8cwMHKckerv+1H2Nvsd
OfeqX0+4RzWU+wRx2emMGMZZdHSx8M/i45hb0P5hbNEF99L35/SrSTSzhTZdOriD
t/LQOcKBoNXY+iw3EUFM0gvRGU0kaEVBKAHtbYhtoHc48QLEyrsVaMqmrjCmpeF/
JOcClhzJfFW3cZ/SlhcTEayF0ntogYLR2cMzIwQhhSj5L/Kl7I7uxNxZhK1DS98n
q8oGAxHufEAluPrRpDQfI+jeQ4h/YYKcXPW3Vn7VQAGOqIi6gTlUxrmEbyCDF70E
xj5t3wfSUmDa1N+hLRMdEAI+IjRRHDSx2Lhj/QcoPIZPWwKjBz9CBL92og==
```