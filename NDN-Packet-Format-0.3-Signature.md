# NDN Packet Format Specification version 0.3

## Signature

### Data Signature

NDN 데이터 패킷 서명은 `SignatureInfo` 와 `SignatureValue` 라는 두 개의 연속적인 TLV 요소로 정의됩니다.

```
DataSignature = SignatureInfo SignatureValue

SignatureInfo = SIGNATURE-INFO-TYPE TLV-LENGTH
                  SignatureType
                  [KeyLocator]

SignatureValue = SIGNATURE-VALUE-TYPE TLV-LENGTH *OCTET
```

`SignatureInfo` 요소는 사용 된 디지털 서명 알고리즘과 [KeyLocator]() 와 같은 상위 인증서를 찾기위한 기타 관련 정보를 완전히 설명합니다.

`SignatureValue` 요소는 서명의 실제 비트를 보유합니다. 이 요소의 TLV-VALUE 의 정확한 인코딩은 특정 서명 유형에 따라 다릅니다. 자세한 내용은 [Different Types of Signatures]() 을 참조하십시오.

`SignatureValue` 에 포함 된 암호화 서명은 `Name` 에서 시작하여 `SignatureValue` 까지 포함하지 않는 `Data` 내부의 모든 TLV 요소를 포함합니다. 이러한 TLV 요소는 이로써 데이터 패킷의 _"signed portion"_ 이라고 합니다.

### Interest Signature

NDN Interest 패킷 서명은 `InterestSignatureInfo` 및 `InterestSignatureValue` 라는 두 개의 연속적인 TLV 요소로 정의됩니다.

```
InterestSignature = InterestSignatureInfo InterestSignatureValue

InterestSignatureInfo = INTEREST-SIGNATURE-INFO-TYPE TLV-LENGTH
                          SignatureType
                          [KeyLocator]
                          [SignatureNonce]
                          [SignatureTime]
                          [SignatureSeqNum]

InterestSignatureValue = INTEREST-SIGNATURE-VALUE-TYPE TLV-LENGTH *OCTET
```

`InterestSignatureInfo` 요소는 사용되는 디지털 서명 알고리즘과 [KeyLocator]() 와 같은 상위 인증서를 찾기위한 기타 관련 정보를 완전히 설명합니다. 서명 된 Interest 의 고유성을 보장하고 잠재적 리플레이 공격을 완화하기 위해`InterestSignatureInfo` 요소에는`SignatureNonce`,`SignatureTime`,`SignatureSeqNum` 중 하나 이상의 요소 (아래 설명)가 포함되어야합니다 (SHOULD).

`InterestSignatureValue` 요소는 서명의 실제 비트를 보유합니다. 이 요소의 TLV-VALUE 의 정확한 인코딩은 특정 서명 유형에 따라 다릅니다. 자세한 내용은 [Different Types of Signatures]()을 참조하십시오.

`InterestSignatureValue` 에 포함 된 암호화 서명은 관심 분야의`Name`에있는 모든`NameComponent` 요소를 포함하지만 다음을 포함하지 않습니다.
`ParametersSha256DigestComponent`, 그리고 `ApplicationParameters` 에서 시작하는 완전한 TLV 요소, `InterestSignatureValue` 는 포함되지 않습니다. 이러한 TLV 요소는 이로써 Interest 패킷의 _"signed portion"_ 이라고 합니다.

### Signature Elements

#### SignatureType

```
SignatureType = SIGNATURE-TYPE-TYPE TLV-LENGTH NonNegativeInteger
```

이 사양은 `SignatureType` 에 대해 다음 값을 정의합니다:

|Value|Reference|Description|
|:---|:---|:---|
|1|[DigestSha256](https://named-data.net/doc/NDN-packet-spec/current/signature.html#digestsha256)|SHA-256 다이제스트를 사용한 무결성 보호|
|2|[SignatureSha256WithRsa](https://named-data.net/doc/NDN-packet-spec/current/signature.html#signaturesha256withrsa)|SHA-256 다이제스트에서 RSA 서명을 사용하는 무결성 및 출처 보호|
|3|[SignatureSha256WithEcdsa](https://named-data.net/doc/NDN-packet-spec/current/signature.html#signaturesha256withecdsa)|SHA-256 다이제스트를 통해 ECDSA 서명을 사용한 무결성 및 출처 보호|
|4|[SignatureHmacWithSha256](https://named-data.net/doc/NDN-packet-spec/current/signature.html#signaturehmacwithsha256)|SHA-256 해시 기반 메시지 인증 코드를 사용한 무결성 및 출처 보호|
|2,5-200||향후 할당을 위해 예약 됨|
|>200||Unassigned|

#### KeyLocator

`KeyLocator` 는 인증서 또는 공개 키를 포함하는 다른 데이터 패킷을 가리키는 `Name` 또는 특정 신뢰 모델 내에서 공개 키를 식별하는 `KeyDigest` 를 지정합니다 (신뢰 모델의 정의는 이 범위를 벗어납니다). `KeyLocator` 는 `SignatureInfo` 및 `InterestSignatureInfo` 에서 선택 필드로 정의되어 있지만 특정 서명 유형에는 존재 여부가 필요할 수 있습니다.

```
KeyLocator = KEY-LOCATOR-TYPE TLV-LENGTH (Name / KeyDigest)

KeyDigest = KEY-DIGEST-TYPE TLV-LENGTH *OCTET
```

`Name` 의 정의는 [Name specification]() 을 참조하십시오.

`KeyLocator` 필드에서 `Name` 및 `KeyDigest` 옵션의 적절한 사용에 대한 구체적인 정의는 이 사양의 범위를 벗어납니다. 일반적으로 `Name` 은 해당 인증서를 포함하는 데이터 패킷의 name 을 지정합니다. 그러나 이 name 이 데이터 패킷의 전체 name 인지 또는 여러 데이터 패킷과 일치 할 수 있는 prefix 인지 정의하는 것은 특정 신뢰 모델에 달려 있습니다. 예를 들어 계층적 신뢰 모델 [[BZA + 13]()]은 후자의 접근 방식을 사용하여 클라이언트가 `KeyLocator` (최신 버전의 공개 키 인증서) 가 가리키는 데이터 패킷의 최신 버전을 순서대로 가져 오도록 요구합니다. 공개 키가 아직 취소되지 않았는지 확인합니다.

#### SignatureNonce

```
SignatureNonce = SIGNATURE-NONCE-TYPE TLV-LENGTH 1*OCTET
```

`SignatureNonce` 요소는 서명이 고유하다는 추가 보증을 추가합니다. `SignatureNonce` 요소에 권장되는 최소 길이는 8 옥텟입니다.

#### SignatureTime

```
SignatureTime = SIGNATURE-TIME-TYPE TLV-LENGTH NonNegativeInteger
```

`SignatureTime` 요소의 값은 1970-01-01T00:00:00Z (Unix epoch) 이후 밀리 초로 표시되는 서명의 타임 스탬프입니다. 이 요소는 패킷이 특정 시점에 서명되었음을 나타내는 데 사용할 수 있습니다.

#### SignatureSeqNum

```
SignatureSeqNum = SIGNATURE-SEQ-NUM-TYPE TLV-LENGTH NonNegativeInteger
```

`SignatureSeqNum` 요소는 서명이 고유하다는 추가적인 보증을 추가합니다. `SignatureSeqNum` 은 재생 공격으로부터 보호하는 데 사용할 수 있습니다.