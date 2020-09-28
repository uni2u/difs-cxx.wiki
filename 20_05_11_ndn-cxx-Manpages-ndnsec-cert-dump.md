## ndnsec-cert-dump

### Synopsis

ndnsec-cert-dump [-h] [-p] [-r [-H _host_] [-P _port_]] [-i|-k|-f] _name_

### Description

**ndnsec-cert-dump** 는 **PIB (Public Info Base)** 또는 파일에서 인증서를 읽고 표준 출력에 인쇄합니다.

기본적으로 _name_ 은 인증서 이름으로 해석됩니다.

### Options

**-i, --identity**
- 이름을 신원 이름으로 해석합니다. 지정된 경우 덤프 할 인증서는 ID 의 기본 인증서입니다.

**-k, --key**
- 이름을 키 이름으로 해석합니다. 지정된 경우 덤프 할 인증서가 키의 기본 인증서입니다.

**-f, --file**
- 이름을 인증서가 포함 된 파일의 경로로 해석합니다. 이름이 "-" 이면 표준 입력에서 인증서를 읽습니다.

**-p, --pretty**
- 사람이 읽을 수있는 형식으로 인증서를 인쇄합니다.

### Example

PIB 에서 표준 출력으로 인증서를 덤프합니다.

```
$ ndnsec-cert-dump /ndn/test/david/KEY/ksk-1396913058196/ID-CERT/%00%00%01E%3E%9D%A0%DE
```

사람이 읽을 수있는 형식으로 인증서를 덤프합니다.

```
$ ndnsec-cert-dump -p /ndn/test/david/KEY/ksk-1396913058196/ID-CERT/%00%00%01E%3E%9D%A0%DE
Certificate name:
  /ndn/test/david/KEY/ksk-1396913058196/ID-CERT/%00%00%01E%3E%9D%A0%DE
Validity:
  NotBefore: 20140401T000000
  NotAfter: 20150331T235959
Subject Description:
  2.5.4.41: David
  2.5.4.10: Some Organization
Public key bits:
MIIBIDANBgkqhkiG9w0BAQEFAAOCAQ0AMIIBCAKCAQEAtLq50tpynJ15zExEh9l6
jvh/HOmwhOppr/hTEPYUn2VTh21+JJIg5pHAAH/DQr8Bq5BGrdDUCIShxSxbaHwu
a1y4XgKP1MYBQP/WzcIhIzB/3PBDdmE0jM3Qg6yuk8BOwett3C07GtwW9dfgacwt
aC29xIHnYKfryH/gBSIDUIb38M7ILIDgQeIiQcHGHoFO8CbDtKY2OvVkFNgxowAR
Xn+gtkIfMdE77Z8p0S21pYfdvPuIpVVLy7lnFdwGzyCi3nmbtd/r9NSTepBczWQz
zBbThT7yfeNyHWLu0PZPdz84UpNPsBad3Bx9tT31noIVnt8yyBEfEU1jyEIVkm8U
VQIB
```