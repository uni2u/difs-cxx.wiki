## NDN Certificate Format Version 2.0

서명 확인은 NDN 응용 프로그램에서 일반적인 작업이므로 공개 키 인증 절차를 표준화하기 위해 공통 인증서 형식을 정의하는 것이 중요합니다. 모든 NDN 데이터 패킷이 서명되므로 공개 키를 콘텐츠로 전달하는 데이터 패킷은 개념적으로 인증서입니다. 그러나 데이터 패킷의 사양은 추가 구성 요소가 필요하기 때문에 공통 인증서 형식의 사양으로 충분하지 않습니다. 예를 들어 인증서는 특정 명명 규칙을 따를 수 있으며 유효 기간, 폐기 정보 등을 포함해야 할 수 있습니다.이 사양은 NDN 인증서의 명명 및 구조를 정의하며 NDN 패킷 사양을 보완합니다.

```
                         Overview of NDN certificate format
                            +--------------------------+
                            |           Name           |
                            +--------------------------+
                            |         MetaInfo         |
                            |+------------------------+|
                            || ContentType:  KEY(2)   ||
                            |+------------------------+|
                            |+------------------------+|
                            || FreshnessPeriod: >~ 1h ||
                            |+------------------------+|
                            +--------------------------+
                            |          Content         |
                            |+------------------------+|
                            ||       Public Key       ||
                            |+------------------------+|
                            +--------------------------+
                            |       SignatureInfo      |
                            |+------------------------+|
                            || SignatureType:  ...    ||
                            || KeyLocator:     ...    ||
                            || ValidityPeriod: ...    ||
                            || ...                    ||
                            |+------------------------+|
                            +--------------------------+
                            |       SignatureValue     |
                            +--------------------------+


CertificateV2 = DATA-TYPE TLV-LENGTH
                  Name ; /<NameSpace>/KEY/[KeyId]/[IssuerId]/[Version]
                  MetaInfo ; ContentType = KEY, FreshnessPeriod required
                  Content ; X509PublicKey
                  CertificateV2SignatureInfo
                  SignatureValue

CertificateV2SignatureInfo = SIGNATURE-INFO-TYPE TLV-LENGTH
                               SignatureType
                               KeyLocator
                               ValidityPeriod
                               *CertificateV2Extension
```

### Name

인증서 이름은 아래와 같이 다섯 부분으로 구성됩니다:

```
/<SubjectName>/KEY/[KeyId]/[IssuerId]/[Version]
```

인증서 이름은 공개 key 가 바인딩되는 주제로 시작됩니다. 다음 부분에는 키워드 `KEY` 구성 요소, KeyId, IssuerId 및 버전 구성 요소가 포함됩니다.

`KeyId` 는 인증서 네임 스페이스에 대한 공개 키의 인스턴스를 식별하는 불투명 한 이름 구성 요소입니다. _Key ID_ 의 값은 네임 스페이스 소유자가 제어하며 8 바이트 난수, 공개 키의 SHA-256 다이제스트, 타임 스탬프 또는 간단한 숫자 식별자 일 수 있습니다.

`Issuer ID` 는 인증서 발급자를 식별하기 위한 불투명 한 이름 구성 요소입니다. 이 값은 인증서 발급자가 제어하며 KeyId 와 유사하게 8 바이트 난수, 발급자의 공개 키의 SHA-256 다이제스트 또는 간단한 숫자 식별자 일 수 있습니다.

예를 들면,

```
 /edu/ucla/cs/yingdi/KEY/%03%CD...%F1/%9F%D3...%B7/%FD%d2...%8E
 \_________________/    \___________/ \___________/\___________/
Certificate Namespace      Key Id       Issuer Id     Version
     (Identity)
```

### MetaInfo

인증서의`Content Type` 은 `KEY` (2) 로 설정됩니다.

인증서의 `FreshnessPeriod` 을 명시적으로 지정해야 합니다. 권장 값은 1 시간 (3,600,000 밀리 초) 입니다.

### Content

기본적으로 인증서의 내용은 X509PublicKey 형식으로 인코딩 된 공개 키입니다.

### SignatureInfo

인증서의 SignatureInfo 블록은`ValidityPeriod` 필드를 포함해야합니다. `ValidityPeriod` 에는 ISO 8601 압축 형식 (`yyyymmddTHHMMSS`, 예: "20020131T235959") 의 UTC 타임 스탬프 2 개를 전달하는 `NotBefore` 및 `NotAfter` 라는 두 개의 하위 TLV 필드가 있습니다. ` `NotBefore` 는 인증서가 적용되는 시기를 나타내고 `NotAfter` 는 인증서가 만료되는 시기를 나타냅니다.

> Note
>
> ISO 스타일 문자열을 사용하는 것은 X.509, PGP 및 DNSSEC 와 같은 많은 인증서 시스템에서 채택한 인증서의 유효 기간을 지정하는 규칙입니다.

```
ValidityPeriod = VALIDITY-PERIOD-TYPE TLV-LENGTH
                   NotBefore
                   NotAfter

NotBefore = NOT-BEFORE-TYPE TLV-LENGTH 8DIGIT "T" 6DIGIT

NotAfter = NOT-AFTER-TYPE TLV-LENGTH 8DIGIT "T" 6DIGIT
```

각 TLV 에 대해 TLV-TYPE 코드는 다음과 같이 지정됩니다:

|TLV-TYPE|Assigned code (decimal)|Assigned code (hexadecimal)|
|:---|:---|:---|
|ValidityPeriod|253|0xFD|
|NotBefore|254|0xFE|
|NotAfter|255|0xFF|

#### Extensions

인증서는 선택적으로 SignatureInfo 에 일부 확장을 포함 할 수 있습니다. 확장은 TLV-TYPE 코드 규칙에 따라 중요하거나 중요하지 않을 수 있습니다. 중요한 확장은 유효성 검사기가 확장을 인식하거나 구문 분석 할 수없는 경우 유효성 검사기가 인증서를 거부해야 함을 의미합니다. 중요하지 않은 확장은 유효성 검사기가 확장을 인식 할 수 없거나 구문 분석 할 수없는 경우 유효성 검사기가 확장을 무시할 수 있음을 의미합니다.

TLV-TYPE 코드 범위 [256, 512) 는 확장을 위해 예약되어 있습니다. TLV-TYPE 코드의 마지막 비트는 확장이 중요한지 여부를 나타냅니다. 중요한 경우 `1`, 중요하지 않은 경우 `0` 입니다. 확장이 중요하거나 중요하지 않을 수있는 경우 확장은 마지막 비트에서만 다른 두 개의 TLV-TYPE 코드로 할당되어야합니다.

### Extensions

현재 정의 된 확장을 나열합니다:

|TLV-TYPE|Assigned number (decimal)|Assigned number (hexadecimal)|
|:---|:---|:---|
|AdditionalDescription (non-critical)|258|0x0102|

#### AdditionalDescription

`AdditionalDescription` 은 인증서에 대한 추가 정보를 제공하는 중요하지 않은 확장입니다. 정보는 키-값 쌍 세트로 표현됩니다. 키와 값은 모두 UTF-8 문자열입니다 (예: `"Organization", "UCLA"`). 인증서 발급자는 인증서에 대한 추가 설명을 제공하기 위해 임의의 키-값 쌍을 지정할 수 있습니다.

```
CertificateV2Extension = AdditionalDescription

AdditionalDescription = ADDITIONAL-DESCRIPTION-TYPE TLV-LENGTH
                          1*DescriptionEntry

DescriptionEntry = DESCRIPTION-ENTRY-TYPE TLV-LENGTH
                     DescriptionKey
                     DescriptionValue

DescriptionKey = DESCRIPTION-KEY-TYPE TLV-LENGTH 1*OCTET

DescriptionValue = DESCRIPTION-VALUE-TYPE TLV-LENGTH 1*OCTET
```

|TLV-TYPE|Assigned number (decimal)|Assigned number (hexadecimal)|
|:---|:---|:---|
|DescriptionEntry|512|0x0200|
|DescriptionKey|513|0x0201|
|DescriptionValue|514|0x0202|