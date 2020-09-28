## Validation Error Code

다음 표는 :ndn-cxx:'v2::Validator' 인터페이스에서 반환 될 수 있는 알려진 코드 및 설명 목록을 정의합니다. ndn-cxx 코드베이스 외부의 유효성 검사기 구현에서 다른 오류 코드를 반환 할 수 있습니다.

|Error code|Short ID|Description|
|:---|:---|:---|
|0|NO_ERROR|No error|
|1|INVALID_SIGNATURE|Invalid signature|
|2|NO_SIGNATURE|Missing signature|
|3|CANNOT_RETRIEVE_CERT|Cannot retrieve certificate|
|4|EXPIRED_CERT|Certificate expired|
|5|LOOP_DETECTED|Loop detected in certification chain|
|6|MALFORMED_CERT|Malformed certificate|
|7|EXCEEDED_DEPTH_LIMIT|Exceeded validation depth limit|
|8|INVALID_KEY_LOCATOR|Key locator violates validation policy|
|...|...|...|
|255|IMPLEMENTATION_ERROR|Internal implementation error|

특수화 된 유효성 검사기 구현은 특수 오류를 나타 내기 위해 >= 256 오류 코드를 사용할 수 있습니다.