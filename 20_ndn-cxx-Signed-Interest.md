## Signed Interest

`Signed Interest` 는 인증 된 Interest 를 발행하는 메커니즘입니다.

서명 된 Interest 패킷의 서명은 Interest 이름의 마지막 구성 요소에 포함됩니다. 서명은 이름 구성 요소 TLV에서 두 번째 이름 구성 요소 TLV까지 연속 블록을 포함합니다.

```
+-------------+----------+-----------------------------------------------------------------------------------+
|  Interest   | Interest | +------+--------+--------------------------------------------------+ +----------+ |
| Type (0x01) |  length  | | Name |  Name  | +---------+--   --+---------+---------+---------+| | Other    | |
|             |          | | Type | Length | |Component|  ...  |Component|Component|Component|| | TLVs ... | |
|             |          | |      |        | |  TLV 1  |       | TLV n-2 | TLV n-1 |  TLV n  || | in       | |
|             |          | |      |        | +---------+--   --+---------+---------+---------+| | Interest | |
|             |          | +------+--------+--------------------------------------------------+ +----------+ |
+-------------+----------+-----------------------------------------------------------------------------------+
                                             \                                    /\        /
                                              ----------------  ------------------  ---  ---
                                                              \/                       \/
                                                   Signed portion of Interest       Signature
```

보다 구체적으로 SignedInterest는 4 개의 추가 구성 요소를 갖도록 정의됩니다:

- `<timestamp>`
- `<nonce>`
- `<SignatureInfo>`
- `<SignatureValue>`

예를 들어 `/signed/interest/name` 이름의 경우 CommandInterest 는 다음과 같이 정의됩니다.

```
/signed/interest/name/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>
                     \                                                         /
                      -----------------------------  --------------------------
                                                   \/
                             Additional components of Signed Interest
```

### Signed Interest specific Name components

#### Timestamp component (n-3 th)

n-3 번째 구성 요소의 값은 nonNegativeInteger 로 인코딩 된 관심의 타임 스탬프 (UTC 1970-01-01 00:00:00 의 밀리 초 오프셋 기준) 입니다. 타임 스탬프는 replay 공격으로부터 보호하기 위해 사용될 수 있습니다.

#### Nonce component (n-2 th)

n-2 번째 구성 요소의 값은 Interest 가 고유 할 것 이라는 추가 보증을 위함 임의 값 (nonNegativeInteger 로 인코딩 됨) 입니다.

#### SignatureInfo component (n-1 th)

n-1 번째 구성 요소의 값은 실제 SignatureInfo TLV 입니다.

```
+---------+---------+-------------------+
|Component|Component| +---------------+ |
|   Type  |  Length | | SignatureInfo | |
|         |         | |      TLV      | |
|         |         | +---------------+ |
+---------+---------+-------------------+
|                                       |
|<---------The n-1 th Component-------->|
```

#### SignatureValue component (n th)

n 번째 구성 요소의 값은 실제 SignatureValue TLV 입니다.

```
+---------+---------+--------------------+
|Component|Component| +----------------+ |
|   Type  |  Length | | SignatureValue | |
|         |         | |      TLV       | |
|         |         | +----------------+ |
+---------+---------+--------------------+
|                                        |
|<----------The n th Component---------->|
```

### Signed Interest processing

Interest 수신시, 제작자는 Interest name prefix 에 따라 Interest 서명이 필요한지 여부를 알 수 있어야 합니다. 수령 한 Interest 가 서명되어야하는 경우 다음 세 가지 경우에 무효로 처리됩니다.

- 위의 네 가지 구성 요소 (Timestamp, Nonce, SignatureValue 및 SignatureInfo) 중 하나가 누락되었거나 올바르게 구문 분석 할 수 없습니다.
- 키는 Interest 서명하는 데 신뢰할 수 없습니다.
- 서명은 SignatureInfo 의 KeyLocator 가 가리키는 공개 키로 확인할 수 없습니다.

서명 된 Interest 의 수신자는 타임 스탬프와 서명 된 Interest 의 고유성을 추가로 확인할 수 있습니다 (예 : 서명 된 Interest 이 명령을 전달하는 경우). 이 경우 다음과 같은 경우 서명 된 Interest 가 유효하지 않은 것으로 간주 될 수 있습니다.

타임 스탬프가 이전에 수신 된 타임 스탬프보다 **같거나 이후** 인 유효한 서명 된 Interest.

이 상황을 감지하려면 수신자는 신뢰할 수있는 각 공개 키에 대해 최신 타임 스탬프 상태를 유지해야 합니다 (공개 키 암호화가 사용되므로 개인 키 공유는 권장되지 않습니다. 개인 키 공유가 불가피한 경우 시계 동기화를 유지하는 것은 키 소유자의 책임입니다.) 신뢰할 수 있는 각 공개 키에 대해 상태는 키에 의해 서명 된 첫 번째 유효한 Interest 의 타임 스탬프로 초기화 됩니다. 그 이후로 수령인이 유효한 서명 된 Interest 를 받을 때마다 상태가 업데이트됩니다.

첫 번째 Interest 에 대해서는 state 를 사용할 수 없습니다. 이 특별한 상황을 처리하기 위해 수신자는 유예 간격 (예: 120 초) [current_timestamp-interval/2, current_timestamp+interval/2]에 대해 Interest 의 타임 스탬프를 확인해야 합니다. 타임 스탬프가 간격을 벗어난 경우 첫 번째 Interest 는 유효하지 않습니다.