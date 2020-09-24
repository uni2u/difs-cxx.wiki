# NDN Packet Format Specification version 0.3

## Signed Interest

**Signed Interest** 는 인증 된 Interest 를 발행하는 메커니즘입니다.

Signed Interest 는 다음과 같은 Interest 입니다:

- Name 은 `ParametersSha256DigestComponent` 로 끝납니다.
- `InterestSignature` 가 있습니다.

`InterestSignature` 에 대한 자세한 내용은 [Interest Signature section](https://github.com/uni2u/difs-cxx/wiki/06_NDN-Packet-Format-0.3-Signature#Interest-Signature) 을 참조하십시오.

### Construction of Signed Interest

다음 절차는 Interest 의 서명을 설명합니다:

1. 위치에 관계없이 `Name` 에서 모든 `ParametersSha256DigestComponent` 구성 요소가있는 경우 제거합니다.
2. `ApplicationParameters` 요소가 없으면 Interest 에 길이가 0 인 `ApplicationParameters` 요소를 추가합니다.
3. `InterestSignatureInfo` 요소를 준비하고 Interest 끝에 추가하십시오.
4. [Interest Signature section](https://github.com/uni2u/difs-cxx/wiki/06_NDN-Packet-Format-0.3-Signature#Interest-Signature) 에 따라 암호화 서명을 계산합니다.
5. 계산 된 서명을 Interest 끝에 `InterestSignatureValue` 요소로 삽입합니다.
6. [Interest Parameters Digest Component](https://github.com/uni2u/difs-cxx/wiki/03_NDN-Packet-Format-0.3-Name#Implicit-Digest-Component) 섹션에 따라 `ParametersSha256DigestComponent` 를 계산하고 `Name` 끝에 추가합니다.

### Signed Interest processing

Interest 를 받으면 생산자는 Interest Name prefix 에 따라 Interest 서명이 필요한지 여부를 알 수 있어야 합니다. 수신 된 Interest 에 서명이 필요한 경우 애플리케이션 프로토콜 또는 생산자는 `InterestSignatureInfo` 에 `SignatureNonce`/`SignatureTime`/`SignatureSeqNum` 이 있어야하는지 여부를 명시적으로 정의해야 합니다. 필수 요소가 누락 된 경우 Interest 를 유효하지 않은 것으로 처리하십시오. 또한 다음 조건 중 하나에 해당하는 경우 서명 된 Interest 를 무효로 취급해야 합니다.

1. last name 구성 요소가 `ParametersSha256DigestComponent` 가 아니거나 [Interest Parameters Digest Component](https://github.com/uni2u/difs-cxx/wiki/03_NDN-Packet-Format-0.3-Name#Implicit-Digest-Component) 섹션에 따라 TLV-VALUE 가 올바르지 않습니다.
2. `InterestSignatureInfo` 요소가 누락되었거나 `InterestSignatureInfo` 요소에서 필수 하위 요소가 누락되었습니다.
3. `InterestSignatureValue` 요소가 없습니다.
4. 서명은 암호화 방식으로 확인할 수 없습니다.
5. 서명을 만드는 데 사용 된 키는 Interest 서명에 사용할 수 없습니다.
6. `InterestSignatureInfo` 에 `SignatureTime` (_t_)이 있는 경우:

동일한 키와 함께 사용 된 마지막 기록 된 `SignatureTime` (_t0_) 을 조회합니다. 이전 레코드가 없는 경우 `CurrentTime-GracePeriod` 를 사용하십시오. 권장 유예 기간은 60 초입니다. _t0_> = _t_ 인 경우 Interest 는 유효하지 않은 것으로 간주합니다. 서명 된 Interest 가 이 규칙과 다른 모든 규칙에 따라 검증 된 경우 _t0_ 을 _t_ 로 업데이트합니다.

> Note
>
> 개인 키를 공유하지 않는 것이 좋습니다. 개인 키 공유가 불가피한 경우 시계를 동기화 상태로 유지하는 것은 키 소유자의 책임입니다.

7. `SignatureNonce` 가 있는 경우:

이 확인을 수행하려면 수신자는 특정 서명 키와 함께 사용되는 이전에 수신 된 Signed Interests 에 포함 된 `SignatureNonce` 목록을 기억해야 합니다. 현재 서명 된 Interest 에 포함 된 `SignatureNonce` 가 동일한 키로 사용 된 기록 된 `SignatureNonce` 의 반복인지 확인합니다. 반복 인 경우 Interest 를 유효하지 않은 것으로 취급하십시오. 서명 된 관심사가 이 규칙과 다른 모든 규칙에 따라 검증 된 경우 새로 수신 된 `SignatureNonce` 를 `SignatureNonce` 목록에 추가합니다.

> Note
>
> 수신자가 기억하는 `SignatureNonce` 목록의 크기와 각 `SignatureNonce` 의 수명은 애플리케이션 프로토콜의 필요에 따라 다릅니다.

8. `SignatureSeqNum` (_s_) 이 있는 경우:

동일한 키와 함께 사용 된 마지막 기록 된 `SignatureSeqNum` (_s0_) 을 조회합니다. _s0_> = _s_ 인 경우 Interest 는 유효하지 않은 것으로 간주합니다. 이전 레코드가 없는 경우 애플리케이션 정책에 대해 _s_ 를 확인하십시오. _s_ 가 응용 프로그램 정책을 충족하지 않으면 서명 된 Interest 를 유효하지 않은 것으로 취급합니다. 서명 된 Interest 가 이 규칙과 다른 모든 규칙에 따라 검증 된 경우 _s0_ 을 _s_ 로 업데이트합니다.

> Note
>
> 처음 수신 된 `SignatureSeqNum` 은 애플리케이션의 정책을 충족하는 경우에만 유효한 것으로 간주됩니다. 예를 들어, 응용 프로그램은 첫 번째`SeqNum` 이 0 또는 1 과 같은 최소값이거나 발신자와 수신자가 모두 동의하는 값일 수 있다고 결정할 수 있습니다.