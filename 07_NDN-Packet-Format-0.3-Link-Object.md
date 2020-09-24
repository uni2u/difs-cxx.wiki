# NDN Packet Format Specification version 0.3

## Link Object

Link Object 는 다음과 같이 정의 된 [Data packet](https://github.com/uni2u/difs-cxx/wiki/05_NDN-Packet-Format-0.3-Data-Packet#Data-Packet) 패킷의 특수한 형식입니다.

```
LinkObject = DATA-TYPE TLV-LENGTH
               Name
               MetaInfo ; ContentType == LINK
               LinkContent
               Signature

LinkContent = CONTENT-TYPE TLV-LENGTH 1*Delegation

Delegation = LINK-DELEGATION-TYPE TLV-LENGTH Preference Name

Preference = LINK-PREFERENCE-TYPE TLV-LENGTH NonNegativeInteger
```

Link Object 는 데이터 패킷으로, 콘텐츠에는 하나 이상의 이름 위임 목록 (이름 쌍 및 관련 우선 순위) 이 포함됩니다. LinkObject 는 Interest 패킷의 `ForwardingHint` 가이더를 유도하는 데 사용할 수 있습니다.

`LinkContent` 의 위임 목록은 선호도 값에 따라 오름차순 (즉, 가장 낮은 값이 먼저) 으로 정렬되어야합니다 (SHOULD).

LinkContent 에서 각 위임은 고유 한 Name 을 가져야합니다.