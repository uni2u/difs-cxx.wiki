# Tpm Class

TPM (Trusted Platform Module) 은 사용자 암호화 키의 비공개 부분을 저장합니다. 저장된 정보의 형식과 위치는 TPM 로케이터로 표시됩니다. TPM 은 공개 키 및 인증서와 같은 관련 정보를 저장하는 [PIB (Public Information Base)](https://github.com/uni2u/difs-cxx/wiki/Pib-Class) 와 함께 작동하도록 설계되었습니다.

TPM 은 또한 서명 및 암호 해독과 같은 암호화 변환 기능을 제공합니다.

TPM 은 통합 프런트엔드 인터페이스와 백엔드 구현으로 구성됩니다. 프런트엔드는 백엔드 구현에서 제공하는 개인 키의 핸들을 캐시합니다.

> Note
>
> Tpm 인스턴스는 KeyChain 에 의해서만 생성되고 관리됩니다. KeyChain getTpm() 메서드에 의해 반환되며 이를 통해 개인 키의 존재를 확인할 수 있습니다.

**[C++]:**
- `#include <ndn-cpp/security/tpm/tpm.hpp>`
- namespace: `ndn`

**[Python]:**
- Module: `pyndn.security.tpm`

**[Java]:**
- Package: `net.named_data.jndn.security.tpm`

## Tpm.hasKey Method

이름이 keyName 인 키가 TPM 에 있는지 확인합니다.

**[C++]:**

```cpp
bool hasKey(
    const Name& keyName
) const;
```

**[Python]:**

```python
# Returns bool
def hasKey(self,
    keyName  # Name
)
```

**[JavaScript]:**

```javascript
// Returns boolean
Tpm.prototype.hasKey = function(
    keyName        // Name
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final boolean hasKey(
    Name keyName
)
```

**Parameters:**

- **_keyName_**
  - The name of the key.

- **_onComplete_**
  - [JavaScript only] (optional) 이것은 부울 결과와 함께 `onComplete(hasKey)` 를 호출합니다. 생략하면 반환 값이 아래에 설명되어 있습니다. (일부 지원 라이브러리는 콜백만 사용하므로 이를 사용하려면 onComplete가 필요합니다.)

- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

**Returns**
- 키가 있으면 true 입니다. [JavaScript only: 그러나 onComplete 가 제공되면 undefined 를 반환하고 위에서 설명한 대로 onComplete 를 사용합니다.]