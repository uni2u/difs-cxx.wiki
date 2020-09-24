# NDN Packet Format Specification version 0.3

## Data Packet

NDN 데이터 패킷은 다음과 같이 정의된 TLV 입니다:

```
Data = DATA-TYPE TLV-LENGTH
         Name
         [MetaInfo]
         [Content]
         DataSignature
```

데이터 패킷은 `Name`, optional information ([MetaInfo](https://github.com/uni2u/difs-cxx/wiki/05_NDN-Packet-Format-0.3-Data-Packet#MetaInfo)) 의 일부 추가 비트 및 디지털 서명 ([DataSignature](https://github.com/uni2u/difs-cxx/wiki/06_NDN-Packet-Format-0.3-Signature#Data-Signature)) 과 함께 임의의 이진 데이터 (optional [Content](https://github.com/uni2u/difs-cxx/wiki/05_NDN-Packet-Format-0.3-Data-Packet#Content) 요소에 보관 됨) 를 나타냅니다.

[TLV evolvability Guidelines](https://github.com/uni2u/difs-cxx/wiki/02_NDN-Packet-Format-0.3-TLV#NDN-TLV-Encoding) 에서 권장하는 대로 인식되지 않은 중요하지 않은 TLV 요소가 데이터 패킷에 나타날 수 있습니다. 그러나 `Name` 요소 앞에 표시되지 않아야 합니다.

### Name

[Name](https://github.com/uni2u/difs-cxx/wiki/03_NDN-Packet-Format-0.3-Name#Name) 문서를 참조하십시오.

### MetaInfo

```
MetaInfo = META-INFO-TYPE TLV-LENGTH
             [ContentType]
             [FreshnessPeriod]
             [FinalBlockId]
```

#### ContentType

```
ContentType = CONTENT-TYPE-TYPE TLV-LENGTH NonNegativeInteger
```

현재 정의된 ContentType 은 다음과 같습니다:

| ContentType | Assigned number | Description of the content |
|:---|:---|:---|
|BLOB|0|Data Name 으로 식별되는 페이로드; 이것이 기본 ContentType 입니다.|
|LINK|1|위임 목록 ([Link Object](https://github.com/uni2u/difs-cxx/wiki/07_NDN-Packet-Format-0.3-Link-Object#Link-Object) 참조)|
|KEY|2|public key|
|NACK|3|application-level NACK|

다른 ContentType 번호는 [NDN Packet Specification Wiki](https://redmine.named-data.net/projects/ndn-tlv/wiki/ContentType) 에서 정의된 것과 같이 할당 및 유지됩니다.

#### FreshnessPeriod

```
FreshnessPeriod = FRESHNESS-PERIOD-TYPE TLV-LENGTH NonNegativeInteger
```

선택 사항인 `FreshnessPeriod` 는 이 데이터가 도착한 후 "non-fresh" 로 표시하기 전에 노드가 대기해야 하는 시간을 나타냅니다. 인코딩 된 값은 밀리 초입니다. "non-fresh" 데이터는 여전히 유효한 데이터입니다. `FreshnessPeriod` 의 만료는 생산자가 새로운 데이터를 생성했을 수 있음을 의미합니다.

데이터 패킷이 0 보다 큰 `FreshnessPeriod` 를 전달하는 경우 노드는 처음에 이를 "fresh" 로 간주해야 합니다. 데이터가 `FreshnessPeriod` 밀리 초 동안 노드에 상주 한 후 "non-fresh" 로 표시됩니다. 데이터에 `FreshnessPeriod` 가 없거나 0 과 같은 `FreshnessPeriod` 가 있는 경우 즉시 "non-fresh" 로 표시해야 합니다.

Interest 에 `MustBeFresh` 요소가 포함 된 경우 노드는 이 Interest 에 대한 응답으로 "fresh" 데이터를 반환해서는 안됩니다. 그 효과는 "non-fresh" 데이터가 존재하지 않는 경우와 동일합니다 (즉, Interest 가 스토어의 다른 데이터와 일치하거나 실패하면 다른 노드로 전달 될 수 있음). `FreshnessPeriod` 값이 양수인 "non-fresh" 데이터 패킷의 정확한 복제가 노드에 도착하면 노드는 지정된 기간 동안 "fresh" 로 다시 표시해야 합니다 (SHOULD).

#### FinalBlockId

```
FinalBlockId = FINAL-BLOCK-ID-TYPE TLV-LENGTH NameComponent
```

선택적 FinalBlockId 는 조각 시퀀스에서 최종 블록을 식별합니다. 최종 블록 자체에 있어야하며 소비자에게 최종 경고를 제공하기 위해 다른 조각에도 존재할 수 있습니다. 여기의 값은 최종 블록의 마지막 명시적 name component 와 같아야 합니다.

### Content

```
Content = CONTENT-TYPE TLV-LENGTH *OCTET
```

`Content` 요소는 임의의 바이트 시퀀스를 전달할 수 있습니다.