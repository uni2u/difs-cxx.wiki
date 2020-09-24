# NDN Packet Format Specification version 0.3

## Type-Length-Value (TLV) Encoding

각 NDN 패킷은 TLV (Type-Length-Value) 형식으로 인코딩 됩니다. NDN Interest 및 데이터 패킷은 첫번째 및 가장 바깥쪽 TLV<sub>0</sub> 의 유형 번호로 구분됩니다.

NDN 패킷은 주로 TLV<sub>0</sub> 내부의 TLV 모음입니다. 일부 TLV 에는 하위 TLV 가 포함될 수 있으며 각 하위 TLV 는 추가 중첩 될 수도 있습니다. 기본 설계 원칙은 TLV<sub>i</sub> 의 순서를 결정적으로 유지하고 중첩 수준을 가능한 한 작게 유지하여 처리 오버헤드와 오류 가능성을 최소화하는 것입니다.

NDN 패킷 형식에는 고정된 패킷헤더가 없으며 프로토콜 버전 번호를 인코딩하지도 않습니다. 대신 설계는 TLV 형식을 사용하여 프로토콜이 시간이 지남에 따라 진화함에 따라 새로운 유형을 추가하고 기존 유형을 단계적으로 제거하는 유연성을 제공합니다. 고정 헤더가 없기 때문에 헤더 오버 헤드없이 매우 작은 크기의 패킷을 효율적으로 지원할 수 있습니다. 네트워크 수준에서 패킷 조각화 지원도 없습니다. 필요할 때마다 NDN 패킷을 조각화하여 홉 단위로 재 조립할 수 있습니다. [[1]](https://named-data.net/publications/techreports/ndn-0032-1-ndn-memo-fragmentation/)

### Variable Size Encoding for Type (T) and Length (L)

(아래 텍스트와 TLV 인코딩 섹션의 텍스트는 Mark Stapp 의 초기 패킷 사양 초안에서 채택되었습니다.)

초기 배포 중 오버헤드를 최소화하고 예측할 수 없는 요구 사항을 충족하기 위해 향후 프로토콜 확장의 유연성을 허용하기 위해 type (T) 및 length (L) 모두 가변 크기 형식을 사용합니다. 구현을 단순화하기 위해 유형과 길이 모두 동일한 인코딩 형식을 사용합니다.

NDN 의 숫자에 대한 가변 길이 인코딩을 다음과 같이 정의합니다:

```
VAR-NUMBER-1 = %x00-FC
VAR-NUMBER-3 = %xFD 2OCTET
VAR-NUMBER-5 = %xFE 4OCTET
VAR-NUMBER-9 = %xFF 8OCTET
```

숫자의 첫번째 옥텟은 실제 숫자를 전달하거나 아래 정의 된대로 다중 옥텟 인코딩이 있음을 나타냅니다:

- 첫번째 옥텟이 252 (0xFC)보다 작거나 같으면 숫자는 해당 옥텟으로 인코딩됩니다.
- 첫번째 옥텟이 253 (0xFD)이면 숫자는 네트워크 바이트 순서로 다음 2 옥텟으로 인코딩됩니다. 이 숫자는 252 (0xFC) 보다 커야합니다.
- 첫번째 옥텟이 254 (0xFE)이면 숫자는 네트워크 바이트 순서로 다음 4 옥텟으로 인코딩됩니다. 이 숫자는 65535 (0xFFFF) 보다 커야합니다.
- 첫번째 옥텟이 255 (0xFF)이면 숫자는 네트워크 바이트 순서로 다음 8 옥텟으로 인코딩됩니다. 이 숫자는 4294967295 (0xFFFFFFFF) 보다 커야합니다.

숫자는 가장 짧은 형식으로 인코딩되어야 합니다. 예를들어 숫자 1024 는 VAR-NUMBER-5 형식의 %xFE00000400 이 아니라 VAR-NUMBER-3 형식의 %xFD0400 으로 인코딩됩니다.

> Note
>
> 이 사양에서 NDN 패킷 형식의 공식 문법은 [Augmented BNF for Syntax Specifications](https://tools.ietf.org/html/rfc5234) 를 사용하여 제공됩니다.

### NDN TLV Encoding

NDN 패킷에 대한 TLV 인코딩은 다음과 같이 정의됩니다:

```
NDN-TLV = TLV-TYPE TLV-LENGTH TLV-VALUE
TLV-TYPE = VAR-NUMBER-1 / VAR-NUMBER-3 / VAR-NUMBER-5
TLV-LENGTH = VAR-NUMBER-1 / VAR-NUMBER-3 / VAR-NUMBER-5 / VAR-NUMBER-9
TLV-VALUE = *OCTET
```

TLV-TYPE 은 `1-4294967295` (포함) 범위에 있어야 합니다. 0 은 유효하지 않은 TLV 요소를 나타내기 위해 예약되어 있으며 와이어에 나타나지 않아야합니다. TLV-TYPE 은 모든 중첩 수준에서 고유해야 합니다. 이 문서의 [TLV-TYPE number assignments](https://github.com/uni2u/difs-cxx/wiki/09_NDN-Packet-Format-0.3-TLV-Type#types) 섹션에는 초기 TLV-TYPE 할당이 나열되어 있습니다.

`TLV-LENGTH` 필드는 `TLV-VALUE` 가 사용하는 바이트 수를 나타냅니다. `TLV-TYPE` 및 `TLV-LENGTH` 필드 자체가 차지하는 바이트 수는 포함되지 않습니다. 특히, 빈 페이로드 TLV 는 0 과 같은 `TLV-LENGTH` 를 전달합니다.

이 인코딩은 컴팩트함과 유연성 사이의 적절한 균형을 제공합니다. 가장 일반적이고 표준화 된 TLV-TYPE 번호는 작은 정수 숫자 공간에서 할당되며 이러한 공통 유형은 컴팩트 한 단일 바이트 인코딩을 사용할 수 있습니다.

### Non-Negative Integer Encoding

NDN 패킷 형식의 많은 TLV 요소는 다음 정의와 함께 음이 아닌 정수를 TLV-VALUE 로 사용합니다.

```
NonNegativeInteger = 1OCTET / 2OCTET / 4OCTET / 8OCTET
```

`NonNegativeInteger` 를 포함하는 TLV 요소의 TLV-LENGTH 는 1, 2, 4 또는 8 이어야 합니다. TLV-LENGTH 에 따라 `NonNegativeInteger` 는 다음과 같이 인코딩됩니다.

- 길이가 1이면 `NonNegativeInteger` 는 1 옥텟으로 인코딩됩니다.
- 길이가 2이면 `NonNegativeInteger` 는 네트워크 바이트 순서로 2 옥텟으로 인코딩됩니다.
- 길이가 4이면 `NonNegativeInteger` 는 네트워크 바이트 순서로 4 옥텟으로 인코딩됩니다.
- 길이가 8이면 `NonNegativeInteger` 는 네트워크 바이트 순서로 8 옥텟으로 인코딩됩니다.

다음은 16 진수 형식의 값 구성 요소로 `NonNegativeInteger` 가 있는 TLV 의 몇 가지 예를 보여줍니다 (여기서 TT 는 TLV-TYPE, TLV-LENGTH, TLV-VALUE).

```
0     => TT0100
1     => TT0101
255   => TT01FF
256   => TT020100
65535 => TT02FFFF
65536 => TT0400010000
```

### Considerations for Evolvability of TLV-Based Encoding

TLV 기반 프로토콜이 플래그 날짜없이 시간이 지남에 따라 발전 할 수 있도록하기 위해 TLV-TYPE 번호의 최하위 비트 (특정 network/library/application TLV 요소의 사양에 의해 재정의되지 않는 한) 가 해당 TLV 여부를 나타내기 위해 예약됩니다. 요소는 "critical" 또는 "non-critical" 입니다. 규정을 준수하는 TLV 형식 디코더는 해당 사양에 정의된 인식된 요소의 순서, 수량 및 존재 요구 사항을 따라야합니다. 동시에 디코더가 인식되지 않거나 순서가 잘못된 요소를 발견하면 동작은 다음과 같아야 합니다.

- 요소의 TLV-TYPE 번호 중 최하위 비트가 1 이면 디코딩을 중단하고 오류를보고합니다.
- 요소의 TLV-TYPE 번호의 최하위 비트가 0 이면 요소를 무시하고 디코딩을 계속합니다.
- TLV-TYPE 번호 0-31 (포함)은 "grandfathered" 이며 패킷 처리를 위해 모두 "critical" 로 지정됩니다.

> Note
>
> 인식된 요소가 사양을 위반하는 요소 순서에 나타나면 순서가 잘못된 것으로 간주됩니다. 예를 들어, - 사양이 시퀀스 {`F1` `F2` `F3`} 를 정의 할 때 요소 `F3` 은 시퀀스 {`F1` `F3` `F2`} 에서 순서를 벗어납니다. - {`F1` `F2?` `F3`} 사양의 경우 (즉,`F2` 가 선택 사항인 경우 `F2` 는 동일한 시퀀스 {`F1` `F3` `F2`} 에서 순서가 맞지 않습니다.