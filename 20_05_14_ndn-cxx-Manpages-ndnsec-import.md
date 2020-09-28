## ndnsec-import

### Synopsis

ndnsec-import [-h] [-P _passphrase_] _file_

### Description

**ndnsec-import** 는 **ndnsec-export** 로 생성 된 파일에서 인증서와 개인 키를 가져옵니다. 개인 키를 암호화하는 데 사용되는 암호를 묻습니다.

_file_ 이 "-" 이면 표준 입력에서 읽습니다.

### Options

**-P <passphrase>, --password <passphrase>**
- 내보내기에 사용할 암호입니다. 비어 있거나 지정되지 않은 경우 사용자는 터미널에 암호를 입력하라는 대화식으로 요청됩니다. 이 옵션을 통해 암호를 지정하는 것은 잠재적으로 셸의 기록에 기록되고 **ps** 출력 등에 표시 될 수 있으므로 안전하지 않습니다.

### Example

파일에서 인증서와 개인 키를 가져옵니다.

```
$ ndnsec-import alice.ndnkey
```