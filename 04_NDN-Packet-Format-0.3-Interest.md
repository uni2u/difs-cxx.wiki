# NDN Packet Format Specification version 0.3

## Interest Packet

NDN Interest 패킷은 다음과 같이 정의된 TLV 입니다:

```
Interest = INTEREST-TYPE TLV-LENGTH
             Name
             [CanBePrefix]
             [MustBeFresh]
             [ForwardingHint]
             [Nonce]
             [InterestLifetime]
             [HopLimit]
             [ApplicationParameters [InterestSignature]]
```

`Name` 은 Interest 패킷에서 유일한 필수 요소입니다. Interest 가 네트워크 링크를 통해 전송 될 때 `Nonce` 가 필요합니다. 즉, 준수 전달자 (compliant forwarder) 는 Interest 가 누락 된 경우 Nonce 요소로 Interest 를 늘려야합니다. `CanBePrefix`, `MustBeFresh`, `InterestLifetime` 및 `ForwardingHint` 는 Interest 일치 또는 전달을 안내하는 선택적 요소입니다. Interest 에는 선택적인`ApplicationParameters` 요소도 포함될 수 있습니다.

Interest 에 `InterestSignature` 가 포함되어 있으면 Signed Interest 로 간주됩니다. 자세한 내용은 [Signed Interest](https://github.com/uni2u/difs-cxx/wiki/08_NDN-Packet-Format-0.3-Signed-Interest) 섹션을 참조하십시오.

[TLV evolvability Guidelines](https://github.com/uni2u/difs-cxx/wiki/02_NDN-Packet-Format-0.3-TLV#NDN-TLV-Encoding) 에서 권장하는 대로 인식되지 않는 중요하지 않은 TLV 요소가 Interest 패킷에 나타날 수 있습니다. 그러나 `Name` 요소 앞에 표시되지 않아야 합니다.

### Name

자세한 내용은 [Name]() 섹션을 참조하십시오.

Interest 에 넣을 수 있는 `Name` 요소는 최소한 하나의 name component 를 갖도록 추가로 제한됩니다. name component 가 없는 Name TLV 를 포함하는 Interest 는 반드시 폐기되어야 합니다.

### CanBePrefix

```
CanBePrefix = CAN-BE-PREFIX-TYPE
              TLV-LENGTH ; == 0
```

존재하는 경우, Interest 의 `Name` 요소는 요청 된 데이터 패킷의 prefix, 정확한 name 또는 전체 name 입니다.

존재하지 않는 경우 `Name` 요소는 데이터 패킷의 정확한 name 이거나 전체 name 입니다.

- `Name` 의 마지막 구성 요소에 `ImplicitSha256DigestComponent` 유형이 있는 경우 Interest 는 암시적 다이제스트 구성 요소를 포함하는 전체 name 을 가진 데이터 패킷에만 일치 할 수 있습니다.
- 마지막 구성 요소에 다른 유형이 있는 경우 암시적 다이제스트 구성 요소를 고려하지 않고 Interest 의 `Name` 요소에 있는 모든 name component 가 Data 의 `Name` 요소에 있는 component 와 같으면 Interest 가 Data 와 일치합니다.

### MustBeFresh

```
MustBeFresh = MUST-BE-FRESH-TYPE
              TLV-LENGTH ; == 0
```

'MustBeFresh' 요소의 유무는 CS (Content Store) 가 오래된 데이터로 Interest 를 충족시킬 수 있는지 여부를 나타냅니다. 자세한 내용은 [FreshnessPeriod 섹션]() 을 참조하십시오.

### ForwardingHint

```
ForwardingHint = FORWARDING-HINT-TYPE TLV-LENGTH 1*Delegation
```

ForwardingHint 요소에는 [Link Object section]() 에 정의된 이름 위임 (name delegations) 목록이 포함됩니다. 각 위임은 위임 경로를 따라 Interest 를 전달하여 요청된 데이터 패킷을 검색 할 수 있음을 의미합니다. `ForwardingHint` 를 사용하는 Interests 에 대한 전달 로직의 세부 사항은 별도의 문서에 정의됩니다.

### Nonce

Nonce 는 다음과 같이 정의됩니다:

```
Nonce = NONCE-TYPE
        TLV-LENGTH ; == 4
        4OCTET
```

Nonce 는 무작위로 생성 된 4 옥텟 문자열을 전달합니다. Name 과 Nonce 의 조합은 Interest 패킷을 고유하게 식별해야 합니다. 반복되는 Interest 를 감지하는데 사용됩니다.

### InterestLifetime

```
InterestLifetime = INTEREST-LIFETIME-TYPE TLV-LENGTH NonNegativeInteger
```

`InterestLifetime` 은 Interest 가 timeout 되기 전까지 남은 (대략적인) 시간을 나타냅니다. 값은 밀리 초 입니다. 타임 아웃은 현재 노드에서 Interest 의 도착 시간에 상대적 입니다.

Interests 를 전달하는 노드는 전달하기 전에 노드에서 소요 된 시간을 고려하여 수명을 줄일 수 있지만 반드시 그렇게 할 필요는 없습니다. 이러한 조정은 비교적 큰 지연 (초 단위로 측정) 에 대해서만 수행하는 것이 좋습니다.

`InterestLifetime` 의 값을 설정하는 어플리케이션 입니다. `InterestLifetime` 요소를 생략하면 기본값 인 4 초 (4000) 가 사용됩니다. 전달하기 전에 누락된 요소를 추가 할 수 있습니다.

### HopLimit

```
HopLimit = HOP-LIMIT-TYPE
           TLV-LENGTH ; == 1
           OCTET
```

선택적인 `HopLimit` 요소는 Interest 가 전달 될 수 있는 홉 수를 나타냅니다. 값은 0-255 범위의 부호없는 1 바이트 정수 값으로 인코딩 됩니다.

요소가 있는 경우:

- `HopLimit` 값이 1 보다 크거나 같으면 노드는 패킷을 수락하고 인코딩 된 값을 1 만큼 줄여야 합니다. `HopLimit` 값이 0 이 되면 노드는 Interest 를 로컬에서 충족 할 수 있습니다 (캐시 또는 local faces), 지역이 아닌 face 에 Interest 를 전달해서는 안됩니다.
- `HopLimit` 이 0 이면 노드는 패킷을 삭제해야 합니다.

생략 된 경우:

- 노드는 패킷을 받아 들여야 합니다.
- 원하는 경우 노드는`HopLimit` 요소를 사용하여 Interest 를 늘릴 수 있습니다.

### ApplicationParameters

```
ApplicationParameters = APPLICATION-PARAMETERS-TYPE TLV-LENGTH *OCTET
```

`ApplicationParameters` 요소는 데이터 요청을 매개 변수화 하는 임의의 데이터를 전달할 수 있습니다. Interest 의 Name 은 매개 변수화 된 Interest 분야의 고유성과 무결성을 보장하기 위해 Interest 분야 매개 변수 요약 구성 요소를 포함해야 합니다 (추가 세부 사항은 [Parameters Digest Component section](https://github.com/uni2u/difs-cxx/wiki/03_NDN-Packet-Format-0.3-Name#Parameters-Digest-Component) 참조).