# NDN Packet Format Specification version 0.3

## Signed Interest

**Signed Interest** 는 인증 된 Interest 를 발행하는 메커니즘입니다.

Signed Interest 는 다음과 같은 Interest 입니다:

- Name 은 `ParametersSha256DigestComponent` 로 끝납니다.
- `InterestSignature` 가 있습니다.

`InterestSignature` 에 대한 자세한 내용은 [Interest Signature section]() 을 참조하십시오.

### Construction of Signed Interest

