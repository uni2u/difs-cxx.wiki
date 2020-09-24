# NDN Packet Format Specification version 0.3

## Changes

### Version 0.3

- [IETF Augmented BNF (RFC 5234)]() 를 사용하여 TLV 구문 사양 다시 작성
  - TLV-TYPE 및 TLV-LENGTH 번호에 대해 가장 짧은 인코딩이 필요합니다.

- **Interest**
  - `Selectors` 요소 제거
  - 이름 뒤에 선택적 `CanBePrefix` 요소 추가
  - 선택적 `MustBeFresh` 요소를 `CanBePrefix` 뒤로 이동
  - 선택적 `ForwardingHint` 요소를 `MustBeFresh` 뒤 (`Nonce` 앞) 로 이동
  - 선택적 `HopLimit` 요소 추가
  - 선택적 `ApplicationParameters` 요소 추가
  - 두 개의 새 요소 인 `InterestSignatureInfo` 및 `InterestSignatureValue` 를 사용하여 Signed Interest 에 대한 새 사양을 정의합니다.

- **Data**
  - `MetaInfo` 및 `Content` 요소를 선택 사항으로 설정
  - 생략 된 (또는 0으로 설정된) `FreshnessPeriod` 요소의 의미 변경: `MustBeFresh` 로 Interests 를 충족시키는 데 사용할 수 없습니다.

- **Name**
  - name component type 에 대한 제한을 해제하여 `1`-`32767` 범위의 유형을 허용합니다.
  - 이름 URI 인코딩의 올바른 정의: PLUS `+` 의 이스케이프되지 않은 인코딩을 허용하지 않고 TILDE `~` 를 허용합니다.
  - `ParametersSha256DigestComponent` 추가

- **Signature**
  - NIST 곡선 P-256 을 사용하여 `SignatureSha256WithEcdsa` 서명 유형을 지원하려면 모든 호환 구현이 필요합니다.
  - 미래 보장을 위해 데이터 패킷의 서명 된 부분 재정의