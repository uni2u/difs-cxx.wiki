# Pib Class

일반적으로 PIB (Public Information Base)는 사용자 암호화 키의 공개 부분을 저장합니다. 저장된 정보의 형식과 위치는 PIB 로케이터로 표시됩니다. PIB 는 개인 키를 저장하는 [TPM (Trusted Platform Module)](https://github.com/uni2u/difs-cxx/wiki/Tpm-Class) 과 함께 작동하도록 설계되었습니다. PIB 와 TPM 간에 일대일 연결이 있으므로 PIB 에서 TPM 로케이터를 기록하여 이 연결을 적용하고 일치하지 않는 PIB 및 TPM 에서 작동하지 않도록 합니다.

PIB 의 정보는 Identity-Key-Certificate 의 계층 구조로 구성됩니다. 최상위 수준에서 이 Pib 클래스는 ID 에 대한 액세스를 제공하고 기본 ID 를 설정할 수 있습니다. PibIdentity Object 를 가져온 후 ID 속성 (예: PibKey Objevct) 에 액세스 할 수 있습니다. (마찬가지로 CertificateV2 Object 는 PibKey Object 에서 얻을 수 있습니다.)

> NOTE
>
> Tpm 인스턴스는 KeyChain 에 의해서만 생성되고 관리됩니다. KeyChain getTpm() 메서드에 의해 반환되며 이를 통해 개인 키의 존재를 확인할 수 있습니다.

**[C++]:**
- `#include <ndn-cpp/security/pib/pib.hpp>`
- namespace: `ndn`

**[Python]:**
- Module: `pyndn.security.pib`

**[Java]:**
- Package: `net.named_data.jndn.security.pib`

## Pib.getDefaultIdentity Method

기본 ID 를 가져옵니다.


**[C++]:**

```cpp
ptr_lib::shared_ptr<PibIdentity> getDefaultIdentity();
```

**[Python]:**

```python
# Returns PibIdentity
def getDefaultIdentity(self)
```

**[JavaScript]:**

```javascript
// Returns PibIdentity
Pib.prototype.getDefaultIdentity = function(
    [onComplete    // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final PibIdentity getDefaultIdentity()
```

**Parameters:**
- **_onComplete_**
  - [JavaScript only] (optional) PibIdentity Object 와 함께 `onComplete(identity)` 를 호출합니다. 생략하면 반환 값이 아래에 설명되어 있습니다. (일부 지원 라이브러리는 콜백만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)

- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

**Returns:**
- 기본 PibIdentity Object 입니다. [JavaScript only: 그러나 onComplete 가 제공되면 undefined 를 반환하고 위에서 설명한대로 onComplete 를 사용합니다.]

**Throw:**
- 기본 ID 가 없는 경우 `Pib.Error`.

## Pib.getIdentity Method

이름 identityName 으로 ID 를 가져옵니다.

**[C++]:**

```cpp
ptr_lib::shared_ptr<PibIdentity> getIdentity(
    const Name& identityName
) const;
```

**[Python]:**

```python
# Returns PibIdentity
def getIdentity(self,
    identityName  # Name
)
```

**[JavaScript]:**

```javascript
// Returns PibIdentity
Pib.prototype.getIdentity = function(
    identityName   // Name
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final PibIdentity getIdentity(
    Name identityName
)
```

**Parameters:**
- **_identityName_**
  - The name of the identity.

- **_onComplete_**
  - [JavaScript only] (optional) PibIdentity Object 와 함께 `onComplete(identity)` 를 호출합니다. 생략하면 반환 값이 아래에 설명되어 있습니다. (일부 지원 라이브러리는 콜백만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)

- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

**Returns:**
- 기본 PibIdentity Object 입니다. [JavaScript only: 그러나 onComplete 가 제공되면 undefined 를 반환하고 위에서 설명한대로 onComplete 를 사용합니다.]

**Throw:**
- 기본 ID 가 없는 경우 `Pib.Error`.