# KeyChain Class

Keychain 클래스는 ID 관리, 정책 구성, 패킷 서명 및 확인과 같은 보안 라이브러리에 대한 인터페이스 집합을 제공합니다.

**[C++]:**
- `#include <ndn-cpp/security/key-chain.hpp>`
- namespace: `ndn`

**[Python]:**
- Module: `pyndn.security`

**[Java]:**
- Package: `net.named_data.jndn.security`

## KeyChain Constructors

### KeyChain Constructor (default)

플랫폼에 따라 다르며 시스템 또는 사용자가 개별적으로 재정의 할 수 있는 기본 PIB 및 TPM 으로 키 체인을 만듭니다.
이렇게하면 `CertificateV2`, `Pib`, `Tpm`` 및 `Validator` 를 사용하는 보안 `v2` 키 체인이 생성됩니다.


**[C++]:**

```cpp
KeyChain();
```

**[Python]:**

```python
def __init__(self)
```

**[JavaScript]:**

```javascript
var KeyChain = function KeyChain()
```

**[Java]:**

```java
public KeyChain()
```

### KeyChain Constructor (locator strings)

로케이터에 정의된 PIB 및 TPM 을 사용하기 위해 KeyChain 을 생성합니다. 그러면 CertificateV2, [Pib](https://github.com/uni2u/difs-cxx/wiki/Pib-Class), [Tpm](https://github.com/uni2u/difs-cxx/wiki/Tpm-Class) 및 Validator 를 사용하는 보안 v2 키 체인이 생성됩니다.

**[C++]:**

```cpp
KeyChain(
    const std::string& pibLocator,
    const std::string& tpmLocator
    [, bool allowReset]
);
```

**[Python]:**

```python
def __init__(self,
    pibLocator,    # str
    tpmLocator     # str
    [, allowReset  # bool]
)
```

**[JavaScript]:**

```javascript
// Returns Name
var KeyChain = function KeyChain(
    pibLocator,    // string
    tpmLocator     // string
    [, allowReset  // boolean]
)
```

**[Java]:**

```java
public KeyChain(
    String pibLocator,
    String tpmLocator
    [, boolean allowReset]
)
```

**Parameters:**
- pibLocator
  - The PIB locator, e.g., `“pib-sqlite3:/example/dir”.`

- tpmLocator
  - The TPM locator, e.g., `“tpm-memory:”.`

- allowReset
  - (optional) true 면 제공된 tpmLocator 가 PIB 에 있는 것과 일치하지 않을 때 PIB 가 재설정 됩니다. 생략되거나 false 인 경우 재설정을 허용하지 않습니다.

## KeyChain.getDefaultKeyParams Method

키 생성을 위한 기본 매개 변수를 가져옵니다.


**[C++]:**

```cpp
static const KeyParams& getDefaultKeyParams();
```

**[Python]:**

```python
# Returns KeyParams
@staticmethod
def getDefaultKeyParams()
```

**[JavaScript]:**

```javascript
// Returns KeyParams
KeyChain.getDefaultKeyParams = function()
```

**[Java]:**

```java
public static KeyParams getDefaultKeyParams()
```

**Returns:**
- The default KeyParams.

## KeyChain.getPib Method

Identity-Key-Certificate 계층 구조에 액세스하는 데 사용되는 KeyChain 의 Pib Object 를 가져옵니다.

**[C++]:**

```cpp
Pib& getPib();
```

**[Python]:**

```python
# Returns Pib
def getPib(self)
```

**[JavaScript]:**

```japascript
// Returns Pib
KeyChain.prototype.getPib = function()
```

**[Java]:**

```java
public final Pib getPib()
```

**Returns:**
- The Pib object.

## KeyChain.getTpm Method

private key 작업에 사용되는 KeyChain 의 Tpm Object 를 가져옵니다.


**[C++]:**

```cpp
Tpm& getTpm();
```

**[Python]:**

```python
# Returns Tpm
def getTpm(self)
```

**[JavaScript]:**

```javascript
// Returns Tpm
KeyChain.prototype.getTpm = function()
```

**[Java]:**

```java
public final Tpm getTpm()
```

**Returns:**
- The Tpm object.

## KeyChain Identity Management

### KeyChain.createIdentityV2 Method

identityName 에 대한 PibIdentity 를 만듭니다. 이 방법은 ID 가 PIB 에 존재하는지, ID 에 기본 키와 기본 인증서가 있는지 확인합니다. ID 가 없는 경우 이 메서드는 PIB 에 ID 를 만듭니다. ID 의 기본 키가 없는 경우 이 메서드는 키 쌍을 만들고 이를 ID 의 기본 키로 설정합니다. 키의 기본 인증서가 없는 경우 이 방법은 키에 대해 자체 서명 된 인증서를 만듭니다. identityName 이 없고 이전에 기본 ID 가 선택되지 않은 경우 생성 된 ID 가 기본 ID 로 설정됩니다.

**[C++]:**

```cpp
ptr_lib::shared_ptr<PibIdentity> createIdentityV2(
    const Name& identityName
    [, const KeyParams& params]
);
```

**[Python]:**

```python
# Returns PibIdentity
def createIdentityV2(self,
    identityName  # Name
    [, params     # KeyParams]
)
```

**[JavaScript]:**

```javascript
// Returns PibIdentity
KeyChain.prototype.createIdentityV2 = function(
    identityName   // Name
    [, params      // KeyParams]
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final PibIdentity createIdentityV2(
    Name identityName
    [, KeyParams params]
)
```

**Parameters:**
- **_identityName_**
  - The name of the identity.
- **_params_**
  - (optional) ID 에 대해 키를 생성해야 하는 경우 키 매개 변수입니다. 생략하면 `getDefaultKeyParams()` 를 사용합니다.
- **_onComplete_**
  - [JavaScript only] (optional) 생성된 PibIdentity 객체를 사용하여 `onComplete(identity)` 를 호출합니다. 생략하면 반환 값이 아래에 설명되어 있습니다. (일부 지원 라이브러리는 콜백만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

**Returns:**
- 생성된 PibIdentity Object 입니다. [JavaScript only: 그러나 onComplete가 제공되면 undefined를 반환하고 위에서 설명한대로 onComplete를 사용합니다.]

### KeyChain.deleteIdentity Method

Delete the identity. 이 작업 후에는 ID 가 유효하지 않습니다.


**[C++]:**

```cpp
void deleteIdentity(
    PibIdentity& identity
);
```

**[Python]:**

```python
def deleteIdentity(self,
    identity  # PibIdentity
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.deleteIdentity = function(
    identity   // PibIdentity
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void deleteIdentity(
    PibIdentity identity
)
```

**Parameters:**

- **_identity_**
  - The identity to delete.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야 하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.setDefaultIdentity Method

ID 를 기본 ID 로 설정합니다.

**[C++]:**

```cpp
void setDefaultIdentity(
    PibIdentity& identity
);
```

**[Python]:**

```python
def setDefaultIdentity(self,
    identity  # PibIdentity
)
```

**[JavaScript]:**

```javascripte
KeyChain.prototype.setDefaultIdentity = function(
    identity   // PibIdentity
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void setDefaultIdentity(
    PibIdentity identity
)
```

**Parameters:**

- **_identity_**
  - The identity to make the default.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야 하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

## KeyChain Key Management

### KeyChain.createKey Method

params 에 따라 ID 에 대한 PibKey 를 만듭니다. ID 에 기본 키가 선택되지 않은 경우 생성 된 키가 이 ID 의 기본값으로 설정됩니다. 이 방법은 또한 생성 된 키에 대해 자체 서명 된 인증서를 생성합니다.

**[C++]:**

```cpp
ptr_lib::shared_ptr<PibKey> createKey(
    PibIdentity& identity
    [, const KeyParams& params]
);
```

**[Python]:**

```python
# Returns PibKey
def createKey(self,
    identity   # PibIdentity
    [, params  # KeyParams]
)
```

**[JavaScript]:**

```javascript
// Returns PibKey
KeyChain.prototype.createKey = function(
    identity       // PibIdentity
    [, params      // KeyParams]
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final PibKey createKey(
    PibIdentity identity
    [, KeyParams params]
)
```

**Parameters:**
- **_identity_**
  - A valid PibIdentity object.
- **_params_**
  - (optional) 키 생성을 위한 주요 매개 변수입니다. 생략하면 `getDefaultKeyParams()` 를 사용합니다.
- **_onComplete_**
  - [JavaScript only] (optional) 이것은 새로운 PibKey 로 `onComplete(key)` 를 호출합니다. 생략하면 반환 값이 아래에 설명되어 있습니다. (일부 지원 라이브러리는 콜백만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야하며 예외가 있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

**Returns:**
- The ney PibKey. [JavaScript only: 그러나 onComplete 가 제공되면 undefined 를 반환하고 위에서 설명한대로 onComplete 를 사용합니다.]

### KeyChain.deleteKey Method

주어진 ID 의 주어진 키를 삭제하십시오. 키가 무효화됩니다.


**[C++]:**

```cpp
void deleteKey(
    PibIdentity& identity,
    PibKey& key
);
```

**[Python]:**

```python
def deleteKey(self,
    identity  # PibIdentity
    key       # PibKey
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.deleteKey = function(
    identity,      // PibIdentity
    key            // PibKey
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void deleteKey(
    PibIdentity identity,
    PibKey key
)
```

**Parameters:**
- **_identity_**
  - A valid PibIdentity object.
- **_key_**
  - The key to delete.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.setDefaultKey Method

키를 ID 의 기본 키로 설정합니다.

**[C++]:**

```cpp
void setDefaultKey(
    PibIdentity& identity,
    PibKey& key
);
```

**[Python]:**

```python
def setDefaultKey(self,
    identity,  # PibIdentity
    key        # PibKey
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.setDefaultKey = function(
    identity,      // PibIdentity
    key            // PibKey
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void setDefaultKey(
    PibIdentity identity,
    PibKey key
)
```

**Parameters:**
- **_identity_**
  - A valid PibIdentity object.
- **_key_**
  - The key to become the default.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

## KeyChain Certificate Management

### KeyChain.addCertificate Method

키에 대한 인증서를 추가하십시오. 키에 기본 인증서가 선택되지 않은 경우 추가 된 인증서가 이 키의 기본 인증서로 설정됩니다.

**[C++]:**

```cpp
void addCertificate(
    PibKey& key,
    const CertificateV2& certificate
);
```

**[Python]:**

```python
def addCertificate(self,
    key,         # PibKey
    certificate  # CertificateV2
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.addCertificate = function(
    key,         // PibKey
    certificate  // CertificateV2
)
```

**[Java]:**

```java
public final void addCertificate(
    PibKey key,
    CertificateV2 certificate
)
```

**Parameters:**
- **_identity_**
  - A valid PibKey object.
- **_certificate_**
  - 추가 할 인증서 입니다. 그러면 Object 가 복사됩니다.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.deleteCertificate Method

주어진 키에서 주어진 이름의 인증서를 삭제하십시오. 인증서가 없으면 아무 작업도 수행되지 않습니다.

**[C++]:**

```cpp
void deleteCertificate(
    PibKey& key,
    const Name& certificateName
);
```

**[Python]:**

```python
def deleteCertificate(self,
    key,             # PibKey
    certificateName  # Name
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.deleteCertificate = function(
    key,             // PibKey
    certificateName  // Name
    [, onComplete    // function]
    [, onError       // function]
)
```

**[Java]:**

```java
public final void deleteCertificate(
    PibKey key,
    Name certificateName
)
```

**Parameters:**
- **_key_**
  - A valid PibKey object.
- **_certificateName_**
  - 삭제할 인증서의 이름입니다.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.setDefaultCertificate Method

인증서를 키의 기본 인증서로 설정합니다. 인증서가 키에 추가되어 이름이 동일한 경우 잠재적으로 기존 인증서를 재정의 합니다 (함축적 (implicit) 다이제스트를 고려하지 않음).

**[C++]:**

```cpp
void setDefaultCertificate(
    PibKey& key,
    const CertificateV2& certificate
);
```

**[Python]:**

```python
def setDefaultCertificate(self,
    key,         # PibKey
    certificate  # CertificateV2
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.setDefaultCertificate = function(
    key,           // PibKey
    certificate    // CertificateV2
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void setDefaultCertificate(
    PibKey key,
    CertificateV2 certificate
)
```

**Parameters:**
- **_key_**
  - A valid PibKey object.
- **_certificateName_**
  - 기본값이 될 인증서입니다. 그러면 Object 가 복사됩니다.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

## KeyChain Signing Methods

### KeyChain.sign (Data) Method

데이터 Object 를 와이어로 인코딩하고 제공된 서명 매개 변수에 따라 서명하고 서명을 설정합니다.

**[C++]:**

```cpp
void sign(
    Data& data
    [, const SigningInfo& params]
);
```

**[Python]:**

```python
def sign(self,
    data       # Data
    [, params  # SigningInfo]
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.sign = function(
    data           // Data
    [, params      // SigningInfo]
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void sign(
    Data data
    [, SigningInfo params]
)
```

**Parameters:**
- **_data_**
  - 서명 할 데이터 개체입니다. 이는 SigningInfo 매개 변수의 키 유형 및 기타 정보를 기반으로 해당 Signature Object 를 대체하고 wireEncoding 을 업데이트합니다.
- **_params_**
  - (optional) 서명 매개 변수. 생략 된 경우 기본 ID 의 기본 키로 서명합니다.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.sign (Interest) Method

제공된 서명 매개 변수에 따라 Interest 에 서명하십시오. Interest 이름에 SignatureInfo 를 추가하고, 인코딩 된 이름 구성 요소에 서명하고, 서명 비트와 함께 최종 이름 구성 요소를 추가합니다.

**[C++]:**

```cpp
void sign(
    Interest& interest
    [, const SigningInfo& params]
);
```

**[Python]:**

```python
def sign(self,
    interest   # Interest
    [, params  # SigningInfo]
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.sign = function(
    interest       // Interest
    [, params      // SigningInfo]
    [, onComplete  // function]
    [, onError     // function]
)
```

**[Java]:**

```java
public final void sign(
    Interest interest
    [, SigningInfo params]
)
```

**Parameters:**
- **_interest_**
  - 서명 할 Interest Object 입니다. 이것은 SignatureInfo 의 이름 구성 요소와 서명 비트를 추가합니다.
- **_params_**
  - (optional) 서명 매개 변수. 생략 된 경우 기본 ID 의 기본 키로 서명합니다.
- **_onComplete_**
  - [JavaScript only] (optional) 작업이 완료되면 `onComplete()` 를 호출합니다. 생략하면 사용하지 마십시오. (일부 지원 라이브러리는 콜백 만 사용하므로 이를 사용하려면 onComplete 가 필요합니다.)
- **_onError_**
  - [JavaScript only] (optional) 정의 된 경우 onComplete 를 정의해야하며 예외가있는 경우 예외와 함께 `onError(exception)` 를 호출합니다. onComplete 가 정의되었지만 onError 가 정의되지 않은 경우 throw 된 모든 예외를 기록합니다. (일부 지원 라이브러리는 콜백 만 사용하므로 예외 알림을 받으려면 onError 가 필요합니다.)

### KeyChain.signWithSha256 (Data) Method

데이터 Object 를 와이어로 인코딩하고 다이제스트하고 SignatureInfo 를 DigestSha256 으로 설정합니다.

**[C++]:**

```cpp
void signWithSha256(
    Data& data
);
```

**[Python]:**

```python
def signWithSha256(self,
    data  # Data
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.signWithSha256 = function(
    data  // Data
)
```

**[Java]:**

```java
public final void signWithSha256(
    Data data
)
```

**Parameters:**
- **_data_**
  - 서명 할 데이터 Object 입니다. 이것은 서명을 업데이트합니다.

### KeyChain.signWithSha256 (Interest) Method

DigestSha256 에 대한 SignatureInfo 를 Interest 이름에 추가하고, 이름 구성 요소를 다이제스트하고, 서명 비트 (다이제스트) 와 함께 최종 이름 구성 요소를 추가합니다.

**[C++]:**

```cpp
void signWithSha256(
    Interest& interest
);
```

**[Python]:**

```python
def signWithSha256(self,
    interest  # Interest
)
```

**[JavaScript]:**

```javascript
KeyChain.prototype.signWithSha256 = function(
    interest  // Interest
)
```

**[Java]:**

```java
public final void signWithSha256(
    Interest interest
)
```

**Parameters:**
- **_Interest_**
  - 서명 할 Interest Object 입니다. 이것은 SignatureInfo 의 이름 구성 요소와 서명 비트를 추가합니다.