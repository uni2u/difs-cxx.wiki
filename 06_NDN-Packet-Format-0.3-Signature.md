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

`SignatureInfo` 요소는 사용 된 디지털 서명 알고리즘과 [KeyLocator](#KeyLocator) 와 같은 상위 인증서를 찾기위한 기타 관련 정보를 완전히 설명합니다.

`SignatureValue` 요소는 서명의 실제 비트를 보유합니다. 이 요소의 TLV-VALUE 의 정확한 인코딩은 특정 서명 유형에 따라 다릅니다. 자세한 내용은 [Different Types of Signatures](#Different-Types-of-Signatures) 을 참조하십시오.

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

`InterestSignatureInfo` 요소는 사용되는 디지털 서명 알고리즘과 [KeyLocator](#KeyLocator) 와 같은 상위 인증서를 찾기위한 기타 관련 정보를 완전히 설명합니다. 서명 된 Interest 의 고유성을 보장하고 잠재적 리플레이 공격을 완화하기 위해`InterestSignatureInfo` 요소에는`SignatureNonce`,`SignatureTime`,`SignatureSeqNum` 중 하나 이상의 요소 (아래 설명)가 포함되어야합니다 (SHOULD).

`InterestSignatureValue` 요소는 서명의 실제 비트를 보유합니다. 이 요소의 TLV-VALUE 의 정확한 인코딩은 특정 서명 유형에 따라 다릅니다. 자세한 내용은 [Different Types of Signatures](#Different-Types-of-Signatures)을 참조하십시오.

`InterestSignatureValue` 에 포함 된 암호화 서명은 관심 분야의`Name`에있는 모든 `NameComponent` 요소를 포함하지만 다음을 포함하지 않습니다.
`ParametersSha256DigestComponent`, 그리고 `ApplicationParameters` 에서 시작하는 완전한 TLV 요소, `InterestSignatureValue` 는 포함되지 않습니다. 이러한 TLV 요소는 이로써 Interest 패킷의 _"signed portion"_ 이라고 합니다.

### Signature Elements

#### SignatureType

```
SignatureType = SIGNATURE-TYPE-TYPE TLV-LENGTH NonNegativeInteger
```

이 사양은 `SignatureType` 에 대해 다음 값을 정의합니다:

|Value|Reference|Description|
|:---|:---|:---|
|1|[DigestSha256](#DigestSha256)|SHA-256 다이제스트를 사용한 무결성 보호|
|2|[SignatureSha256WithRsa](#SignatureSha256WithRsa)|SHA-256 다이제스트에서 RSA 서명을 사용하는 무결성 및 출처 보호|
|3|[SignatureSha256WithEcdsa](#SignatureSha256WithEcdsa)|SHA-256 다이제스트를 통해 ECDSA 서명을 사용한 무결성 및 출처 보호|
|4|[SignatureHmacWithSha256](#SignatureHmacWithSha256)|SHA-256 해시 기반 메시지 인증 코드를 사용한 무결성 및 출처 보호|
|2,5-200||향후 할당을 위해 예약 됨|
|>200||Unassigned|

#### KeyLocator

`KeyLocator` 는 인증서 또는 공개 키를 포함하는 다른 데이터 패킷을 가리키는 `Name` 또는 특정 신뢰 모델 내에서 공개 키를 식별하는 `KeyDigest` 를 지정합니다 (신뢰 모델의 정의는 이 범위를 벗어납니다). `KeyLocator` 는 `SignatureInfo` 및 `InterestSignatureInfo` 에서 선택 필드로 정의되어 있지만 특정 서명 유형에는 존재 여부가 필요할 수 있습니다.

```
KeyLocator = KEY-LOCATOR-TYPE TLV-LENGTH (Name / KeyDigest)

KeyDigest = KEY-DIGEST-TYPE TLV-LENGTH *OCTET
```

`Name` 의 정의는 [Name specification](https://github.com/uni2u/difs-cxx/wiki/03_NDN-Packet-Format-0.3-Name#Name) 을 참조하십시오.

`KeyLocator` 필드에서 `Name` 및 `KeyDigest` 옵션의 적절한 사용에 대한 구체적인 정의는 이 사양의 범위를 벗어납니다. 일반적으로 `Name` 은 해당 인증서를 포함하는 데이터 패킷의 name 을 지정합니다. 그러나 이 name 이 데이터 패킷의 전체 name 인지 또는 여러 데이터 패킷과 일치 할 수 있는 prefix 인지 정의하는 것은 특정 신뢰 모델에 달려 있습니다. 예를 들어 계층적 신뢰 모델 [[BZA + 13](https://named-data.net/doc/NDN-packet-spec/current/signature.html#testbed-key-management)]은 후자의 접근 방식을 사용하여 클라이언트가 `KeyLocator` (최신 버전의 공개 키 인증서) 가 가리키는 데이터 패킷의 최신 버전을 순서대로 가져 오도록 요구합니다. 공개 키가 아직 취소되지 않았는지 확인합니다.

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

### Different Types of Signatures

각 서명 유형에는 `SignatureInfo` 및 `InterestSignatureInfo` 요소의 형식에 대한 요구 사항이 다릅니다. 다음 섹션에서 이러한 요구 사항은 두 가지 차원으로 지정됩니다.

- `SignatureType` 의 TLV-VALUE
- `KeyLocator` 필수/금지 (required/forbidden) 여부

#### DigestSha256

`DigestSha256` 은 패킷의 출처에 대한 정보 또는 패킷이 원래 소스에서 온 것이라는 보장을 제공하지 않습니다. 이 서명 유형은 전송 중 예기치 않은 수정으로부터 보호해야하는 제한된 상황과 디버그 용도로만 사용됩니다.

`DigestSha256` 은 Interest 또는 Data 패킷의 "signed portion" 의 SHA-256 해시로 정의됩니다.

- `SignatureType` 의 TLV-VALUE 는 0 입니다.
- `KeyLocator` 는 금지되어 있습니다. 존재하는 경우 무시해야 합니다.

```
SignatureValue = SIGNATURE-VALUE-TYPE
                 TLV-LENGTH ; == 32
                 32OCTET ; == SHA-256{Data signed portion}

InterestSignatureValue = INTEREST-SIGNATURE-VALUE-TYPE
                         TLV-LENGTH ; == 32
                         32OCTET ; == SHA-256{Interest signed portion}
```

#### SignatureSha256WithRsa

`SignatureSha256WithRsa` 는 Interest 또는 Data 패킷의 "signed portion" 의 SHA-256 해시를 통해 계산되는 RSA 공개 키 서명을 정의합니다. [RFC 8017, Section 8.2](https://tools.ietf.org/html/rfc8017#section-8.2) 에 정의 된대로 RSASSA-PKCS1-v1_5 서명 체계를 사용합니다.

- `SignatureType` 의 TLV-VALUE 는 1 입니다.
- `KeyLocator` 가 필요합니다.

```
SignatureValue = SIGNATURE-VALUE-TYPE
                 TLV-LENGTH
                 1*OCTET ; == RSA over SHA-256{Data signed portion}

InterestSignatureValue = INTEREST-SIGNATURE-VALUE-TYPE
                         TLV-LENGTH
                         1*OCTET ; == RSA over SHA-256{Interest signed portion}
```

> Note
>
> 이러한 요소의 TLV-LENGTH 는 서명에 사용되는 개인 키의 길이에 따라 다릅니다 (예: 2048 비트 키의 경우 256 바이트).

이 유형의 서명은 확인된 경우 요청된 생산자 (authentication/provenance) 가 패킷을 생성했으며 전송중 (무결성) 변경되지 않았음을 매우 강력하게 보장합니다. [KeyLocator](#KeyLocator)의 `KeyDigest` 옵션은 [RFC 3279](https://tools.ietf.org/html/rfc3279) 에 정의 된대로 RSA 키에 대한 `SubjectPublicKeyInfo` 의 DER 인코딩에 대한 SHA-256 다이제스트로 정의됩니다.

> Note
>
> 특정 발급자 ('KeyLocator') 가 특정 패킷에 서명 할 권한이 있는 경우에 관한 규칙 (신뢰 모델) 을 정의하는 것은 애플리케이션의 책임입니다. 신뢰 모델은 이 사양의 범위를 벗어나지만 일반적으로 신뢰 모델은 키 이름과 데이터 패킷 이름 사이에 권한 부여 규칙을 지정하고 신뢰 앵커를 명확하게 정의해야합니다. 예를 들어, 애플리케이션은 데이터 무결성 및 출처를 보장하기 위해 계층적 신뢰 모델 [[BZA + 13](https://named-data.net/doc/NDN-packet-spec/current/signature.html#testbed-key-management)]을 사용하도록 선택할 수 있습니다.

#### SignatureSha256WithEcdsa

`SignatureSha256WithEcdsa` 는 Interest 또는 Data 패킷의 "signed portion" 의 SHA-256 해시를 통해 계산되는 ECDSA 공개 키 서명을 정의합니다. 이 서명 알고리즘은 [RFC 5753, Section 2.1](https://tools.ietf.org/html/rfc5753#section-2.1) 에 정의되어 있습니다. 모든 NDN 구현은 NIST P-256 곡선으로 이 서명 유형을 지원해야합니다 (MUST).

- `SignatureType` 의 TLV-VALUE 는 3 입니다.
- `KeyLocator` 가 필요합니다.

```
SignatureValue = SIGNATURE-VALUE-TYPE
                 TLV-LENGTH
                 1*OCTET ; == ECDSA over SHA-256{Data signed portion}

InterestSignatureValue = INTEREST-SIGNATURE-VALUE-TYPE
                         TLV-LENGTH
                         1*OCTET ; == ECDSA over SHA-256{Interest signed portion}
```

> Note
>
> 이러한 요소의 TLV-LENGTH 는 서명에 사용되는 특정 타원 곡선에 따라 다릅니다 (예: NIST P-256 곡선의 경우 최대 72 바이트).

이 유형의 서명은 확인된 경우 요청 된 생산자 (인증/출처) 가 패킷을 생성했으며 전송 중 (무결성) 변경되지 않았음을 매우 강력하게 보장합니다. [KeyLocator](#KeyLocator)의 `KeyDigest` 옵션은 [RFC 5480](https://tools.ietf.org/html/rfc5480) 에 정의 된대로 EC 키에 대한 `SubjectPublicKeyInfo` 의 DER 인코딩에 대한 SHA-256 다이제스트로 정의됩니다.

`SignatureSha256WithEcdsa` 의 `SignatureValue` 값은 [RFC 3279, Section 2.2.3](https://tools.ietf.org/html/rfc3279#section-2.2.3) 에 정의 된대로 DER로 인코딩 된 `Ecdsa-Sig-Value` 구조입니다.

#### SignatureHmacWithSha256

`SignatureHmacWithSha256` 은 공유 비밀 키로 솔트 된 SHA-256을 해시 함수로 사용하여 관심 또는 데이터 패킷의 "signed portion" 에 대해 계산되는 해시 기반 메시지 인증 코드 (HMAC) 를 정의합니다. 이 서명 알고리즘은 [RFC 2104, Section 2](https://tools.ietf.org/html/rfc2104#section-2) 에 정의되어 있습니다.

- `SignatureType` 의 TLV-VALUE 는 4 입니다.
- `KeyLocator` 가 필요합니다.

```
SignatureValue = SIGNATURE-VALUE-TYPE
                 TLV-LENGTH ; == 32
                 32OCTET ; == HMAC-SHA-256{Data signed portion}

InterestSignatureValue = INTEREST-SIGNATURE-VALUE-TYPE
                         TLV-LENGTH ; == 32
                         32OCTET ; == HMAC-SHA-256{Interest signed portion}
```

> Note
>
> 공유 비밀 키는 서명에 포함되지 않으며 HMAC 의 보안 속성을 무효화 할 수 있으므로 패킷에 포함되어서는 안됩니다.

> Note
>
> [RFC 2104, Section 3](https://tools.ietf.org/html/rfc2104#section-3) 에 설명 된 것처럼 SHA-256 출력 바이트 길이 (32 바이트) 보다 짧은 공유 키는 사용하지 않는 것이 좋습니다.

서명이 확인하는 경우 이 유형의 서명은 패킷의 신뢰성, 즉 공유 키를 소유 한 당사자가 서명했으며 전송 중에 변경되지 않았음을 보장합니다 (무결성). HMAC 서명을 생성하는 데 사용되는 공유 키는 [KeyLocator](#KeyLocator) 요소로 식별 할 수 있습니다 (예: 애플리케이션의 명명 규칙에 따라 'Name' 사용). 공유 키를 보유한 당사자의 ID 와 공유 키를 연결하는 것은 애플리케이션의 책임입니다.