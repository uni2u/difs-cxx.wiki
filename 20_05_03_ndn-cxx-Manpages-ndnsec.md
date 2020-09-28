## ndnsec

**ndnsec** 는 다양한 NDN 보안 관리 작업을 수행하기 위한 명령 줄 툴킷입니다.

### Synopsis

**ndnsec** _command_ [argument]...

**ndnsec-**_command_ [argument]...

### Description

NDN 보안 데이터는 **PIB (Public Information Base)** (PIB) 및 **Trusted Platform Module** (TPM)의 두 위치에 저장됩니다. ndnsec 툴킷은 NDN 보안 데이터를 관리하고 사용하기위한 명령 줄 인터페이스를 제공합니다.

### Commands

**list**
- 알려진 모든 identities/keys/certificates 나열합니다.

**get-default**
- 기본 identity/key/certificate 표시합니다.

**set-default**
- 기본 Change the default identity/key/certificate 변경합니다.

**delete**
- identity/key/certificate 삭제합니다.

**key-gen**
- ID 에 대한 키를 생성합니다.

**sign-req**
- 인증서 서명 요청을 생성합니다.

**cert-gen**
- ID 에 대한 인증서를 만듭니다.

**cert-dump**
- 인증서를 내 보냅니다.

**cert-install**
- 파일에서 인증서를 가져옵니다.

**export**
- ID 를 SafeBag 로 내 보냅니다.

**import**
- SafeBag 에서 ID 를 가져옵니다.

**unlock-tpm**
- TPM을 잠금 해제합니다.