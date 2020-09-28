## ndnsec-delete

### Synopsis

ndnsec-delete [-h] [-k|-c] _name_

### Description

**ndnsec-delete** 를 사용하면 **PIB (Public Info Base)** 및 **TPM (Trusted Platform Module)** 에서 보안 데이터를 삭제할 수 있습니다.

기본적으로 **ndnsec-delete** 는 이름을 ID 이름으로 해석합니다. ID 가 삭제되면 해당 ID 에 속한 모든 키와 인증서도 삭제됩니다. 키가 삭제되면 해당 키와 관련된 모든 인증서도 삭제됩니다.

### Options

**-k, --delete-key**
- _name_ 을 키 이름으로 해석하고 키 및 관련 데이터를 삭제합니다.

**-c, --delete-cert**
- _name_ 을 인증서 이름으로 해석하고 인증서를 삭제하십시오.

### Exit Status

일반적으로 요청 된 엔티티가 성공적으로 삭제 된 경우 종료 상태는 0 입니다. 삭제할 엔티티가 없는 경우 종료 상태는 1 입니다. 기타 오류의 경우 종료 상태는 2 입니다.

### Example

ID 와 관련된 모든 데이터를 삭제합니다.

```
$ ndnsec-delete /ndn/test/david
```