# NDN Packet Format Specification version 0.3

## Name

NDN Name 은 name 구성 요소의 sequence 를 포함하는 NDN 콘텐츠의 계층적 이름 (hierarchical name) 입니다.

### NDN Name Format

2-level nested TLV 를 사용하여 name 을 나타냅니다. 외부 TLV 의 NAME-TYPE 은 이것이 name 임을 나타냅니다. 내부 TLV 는 다음에 정의된 것 처럼 `NameComponent` 요소입니다.

```
Name = NAME-TYPE TLV-LENGTH *NameComponent

NameComponent = GenericNameComponent /
                ImplicitSha256DigestComponent /
                ParametersSha256DigestComponent /
                OtherTypeComponent

GenericNameComponent = GENERIC-NAME-COMPONENT-TYPE TLV-LENGTH *OCTET

ImplicitSha256DigestComponent = IMPLICIT-SHA256-DIGEST-COMPONENT-TYPE
                                TLV-LENGTH ; == 32
                                32OCTET

ParametersSha256DigestComponent = PARAMETERS-SHA256-DIGEST-COMPONENT-TYPE
                                  TLV-LENGTH ; == 32
                                  32OCTET

OtherTypeComponent = OTHER-TYPE-COMPONENT-TYPE TLV-LENGTH *OCTET

; OTHER-TYPE-COMPONENT-TYPE is a TLV-TYPE in the range 1-65535 (inclusive) other than the above defined types
```

- `GenericNameComponent` 는 값의 내용에 제한이 없는 일반 이름 구성 요소 (generic name component) 입니다.
- `ImplicitSha256DigestComponent` 는 암시적 (implicit) SHA-256 다이제스트 구성 요소이며 32 옥텟의 값을 포함해야 합니다.
- `ParametersSha256DigestComponent` 는 Interest 매개 변수의 SHA-256 다이제스트를 전달하는 구성 요소이며 32 옥텟의 값을 포함해야 합니다.

위의 구성 요소 유형 외에도 `Name` 에는 [Name Component Assignment policy](https://redmine.named-data.net/projects/ndn-tlv/wiki/NameComponentType) 에 의해 관리되는 다른 구성 요소 유형이 포함될 수 있습니다.

이름 구성 요소의 TLV-TYPE 은 `1-65535` (포함) 범위에 있어야 합니다. 이 범위를 벗어난 하위 요소를 포함하는 `Name` 요소는 유효하지 않으며 패킷을 삭제해야 합니다 (SHOULD). 이 요구 사항은 TLV 진화 가능성 지침보다 우선합니다.

### NDN URI Scheme

텍스트 표현의 경우 URI 를 사용하여 NDN name 을 나타내는 것이 편리합니다. RFC 3986 (URI 일반 구문) 을 참조하십시오.

체계 식별자는 `ndn` 입니다.

권한 구성 요소 (익숙한 http 및 ftp URI 체계에서 처음 `//` 뒤의 부분) 는 NDN 과 관련이 없습니다. 존재해서는 안되며 존재하는 경우 무시됩니다.

각 name 구성 요소는 `<type-number>=<escaped-value>` 로 표시됩니다:

- `<type-number>` 는 앞에 0이 없는 10 진수 형식의 구성 요소 TLV-TYPE 입니다.
- `<escaped-value>` 는 다음 규칙에 따라 이스케이프 된 구성 요소의 TLV-VALUE 입니다.
  - 일반 URI 에서 예약되지 않은 문자는 이스케이프 처리되지 않은 상태로 남습니다. US-ASCII 대문자 및 소문자 (A-Z, a-z), 숫자 (0-9) 및 네 가지 특수 문자 HYPHEN (-), PERIOD (.), UNDERSCORE (_) 및 TILDE (~)입니다.
  - 다른 모든 문자는 URI Generic Syntax 의 percent-encoding 방법을 사용하여 이스케이프 됩니다.
  - 상대 URI의 . 및 .. 사용과 충돌하는 이름 구성 요소를 명확하게 나타내기 위해 0 개 이상의 마침표로만 구성된 모든 구성 요소는 세 개의 추가 마침표를 사용하여 인코딩됩니다.

예를 들어, `42=Hello%20world` 는 TLV-TYPE 42 및 TLV-VALUE "Hello world" 의 Name 구성 요소를 나타냅니다.

다음 유형의 이름 구성 요소에는 가독성을 높이기 위해 대체 URI 표현이 있습니다:

- `GenericNameComponent` 는 `<type-number>=` prefix 를 생략 할 수 있습니다. 예를 들어 `Hello%20world` 는 `8=Hello%20world` 와 같습니다.
- `ImplicitSha256DigestComponent` 는 `sha256digest=<hex-value>` 로 표현 될 수 있습니다. `ParametersSha256DigestComponent` 는 `params-sha256=<hex-value>` 로 표현할 수 있습니다.
  - `sha256digest=` 및 `params-sha256=` prefix 는 대소 문자를 구분합니다.
  - `<hex-value>` 는 64 개의 16 진수 시퀀스로 표현되는 TLV-VALUE 입니다. 소문자와 대문자 모두 허용되지만 소문자가 선호됩니다.

For example, sha256digest=893259d98aca58c451453f29ec7dc38688e690dd0b59ef4f3b9d33738bff0b8d, params-sha256=893259d98aca58c451453f29ec7dc38688e690dd0b59ef4f3b9d33738bff0b8d

- 다른 구성 요소 유형은 `<prefix>=<value>` 형식으로 대체 URI 표현을 정의 할 수 있습니다:
  - `<prefix>` 는 대문자 또는 소문자로 시작하고 예약되지 않은 일반 URI 문자로만 구성되는 비어 있지 않은 문자열입니다.
  - `<value>` 는 prefix 에 따라 해석이 다른 문자열입니다.

이러한 대체 표현은 [Name Component Assignment policy](https://redmine.named-data.net/projects/ndn-tlv/wiki/NameComponentType) 에서 정의하여야 합니다.

### Implicit Digest Component

모든 데이터 패킷의 전체 name 에는 모든 데이터 패킷의 name 을 고유하게 만드는 논리적 최종 암시적 (implicit) 다이제스트 구성 요소가 포함됩니다. 암시적 다이제스트 (`ImplicitSha256DigestComponent`) 는 특정 데이터 패킷을 요청하기 위한 Interest name 의 마지막 구성 요소로 Interest 에 나타날 수 있습니다. 'ImplicitSha256DigestComponent' 는 유선으로 전송 될 때 데이터 패킷에 명시적으로 포함되지 않으며 필요한 경우 데이터 패킷 콘텐츠를 기반으로 모든 노드에서 계산되어야합니다.

**implicit digest component** 는 전체 데이터 패킷 비트의 SHA-256 다이제스트로 구성됩니다. 이 다이제스트를 last name 구성 요소로 사용하면 특정 데이터 패킷 하나만 식별 할 수 있습니다.

### Parameters Digest Component

매개변수 다이제스트 구성 요소 (`ParametersSha256DigestComponent`) 에는 Interest 가 끝날 때까지 `ApplicationParameters` 요소를 포함하여 시작하는 Interest 부분에 대해 계산된 SHA-256 다이제스트가 포함됩니다. 이 다이제스트는 주어진 매개변수 세트에 대한 Interest name 의 고유성을 제공하고 검색된 데이터 패킷이 올바른 매개변수 세트에 대해 생성된 응답임을 안전하게 보장합니다.

이 구성 요소는 Interest 분야에 'ApplicationParameters'요소가 포함 된 경우 Interest name 에 나타나야 합니다. 구성 요소의 위치는 응용 프로그램 프로토콜에 의해 결정됩니다. 일반적으로 name 끝에 있지만 version/segment 번호 앞에 있어야합니다. 생산자는 수신된 Interest 의 지정된 부분에 대해 다이제스트를 재계산하고 계산된 다이제스트가 name 의 매개변수 다이제스트 구성 요소와 일치하지 않는 경우 Interest 를 삭제해야 합니다.

### Canonical Order

NDN 패킷 처리의 여러 컨텍스트에서 name 및 name components 의 일관된 순서를 가져야합니다.

개별 name components 순서는 다음과 같이 정의됩니다:

- 구성 요소 `component1` 과 `component2` 의 유형이 서로 다른 경우
  - `TLV-TYPE (component1)` 의 숫자 값이 `TLV-TYPE (component2)` 의 숫자 값보다 작으면 `component1` 은 `component2` 보다 작습니다.

> Note `ImplicitSha256DigestComponent` 의 유형 번호는 다른 유효한 name component 의 유형 번호보다 적도록 보장됩니다.

- 구성 요소의 유형이 동일한 경우
  - a 가 b 보다 짧으면 (즉, 바이트 수가 더 적음) a 가 b 앞에 옵니다.
  - a 와 b 의 길이가 같으면 옥텟 값의 절대 값을 기준으로 사전식 순서로 비교됩니다 (예: memcmp() 연산을 기준으로 정렬).

Name 의 경우 순서는 서로 다른 첫번째 구성 요소의 순서를 기반으로 합니다. 한 name 이 다른 name 의 적절한 prefix 이면 먼저 표시됩니다.

> Note
>
> 표준 순서는 Name 필드의 TLV-VALUE 와이어 인코딩을 직접 비교하여 적용 할 수 있습니다 (즉, Name 요소 자체의 TLV-TYPE 및 TLV-LENGTH 제외).

```cpp
int canonicalOrder(Name lhs, Name rhs)
{
    int result = memcmp(lhs.value(), rhs.value(), min(lhs.value_size(), rhs.value_size()));
    if (result == 0) {
        result = lhs.value_size() - rhs.value_size();
    }
    return result;
}
```