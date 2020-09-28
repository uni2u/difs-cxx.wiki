## ndnsec-export

### Synopsis

ndnsec-export [-h] [-o _file_] [-P _passphrase_] _identity_

### Description

**ndnsec-export** 는 _identity_ 의 기본 인증서와 해당 개인 키를 파일로 내 보냅니다. 개인 키를 암호화하기 위해 암호를 요구합니다. **ndnsec-import** 를 사용하여 결과 파일을 다시 가져올 수 있습니다.

### Options

**-o <file>, --output <file>**
- 표준 출력 대신 지정된 출력 파일에 씁니다.

**-P <passphrase>, --password <passphrase>**
- 내보내기에 사용할 암호입니다. 비어 있거나 지정되지 않은 경우 사용자는 터미널에 암호를 입력하라는 대화식으로 요청됩니다. 이 옵션을 통해 암호를 지정하는 것은 잠재적으로 셸의 기록에 기록되고 **ps** 출력 등에 표시 될 수 있으므로 안전하지 않습니다.

### Example

ID 의 기본 인증서와 개인 키를 파일로 내 보냅니다.

```
$ ndnsec-export -o alice.ndnkey /ndn/test/alice
```

ID 의 기본 인증서와 개인 키를 표준 출력으로 내 보냅니다.

```
$ ndnsec-export /ndn/test/alice
```