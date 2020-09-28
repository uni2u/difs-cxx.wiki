## Validator Configuration File Format

구성 파일을 통해 `Validator` 를 설정할 수 있습니다. 다음으로 구성 파일을 작성하는 방법을 보여줍니다.

구성 파일은 유효성 검사에 사용되는 **Rules** 및 **trust-anchor** 로 구성됩니다. **Rules** 는 유효성 검사기에게 패킷 유효성 검사 방법을 알려주고 **trust-anchors** 는 유효성 검사자에게 즉시 유효한 인증서를 알려줍니다. 다음은 두 개의 규칙과 신뢰 앵커를 포함하는 구성 파일의 예입니다.

```cpp
rule
{
  id "Simple Rule"
  for data
  filter
  {
    type name
    name /localhost/example
    relation is-prefix-of
  }
  checker
  {
    type customized
    sig-type rsa-sha256
    key-locator
    {
      type name
      name /ndn/edu/ucla/yingdi/KEY/1234
      relation equal
    }
  }
}
rule
{
  id "Testbed Validation Rule"
  for data
  checker
  {
    type hierarchical
    sig-type rsa-sha256
  }
}
trust-anchor
{
  type file
  file-name "testbed-trust-anchor.cert"
}
```

> Note
>
> 주의: 규칙의 순서가 중요합니다!

규칙은 두 부분으로 나눌 수 있습니다:

- 첫 번째 부분은 규칙을 적용 할 수있는 패킷을 한정하는 것입니다.
- 두 번째 부분은 추가 검증 프로세스가 필요한지 확인하는 것입니다.

유효성 검사를 위해 패킷이 제공되면 유효성 검사기는 패킷이 자격이되는 규칙을 찾을 때까지 패킷에 대해 **for** 및 **filter** 조건을 사용하여 구성 파일에서 규칙을 하나씩 확인합니다. 그런 다음 일치 규칙의 **checker** 조건을 사용하여 패킷의 유효성을 확인합니다. 패킷이 규칙과 일치하지 않으면 잘못된 패킷으로 처리됩니다. 패킷이 규칙에 의해 일치되면 나머지 규칙은 패킷에 적용되지 않습니다 (즉, 일치 된 규칙이 패킷을 "captures"). 따라서 항상 가장 구체적인 규칙을 먼저 배치해야합니다.

예제 구성에서 첫 번째 규칙은 이름 접두사 `/localhost/example` 아래의 모든 데이터 패킷이 이름 (키 부분) 이 `/ndn/edu/ucla/yingdi/KEY/1234` 인 인증서로 서명되어야 함을 나타냅니다. 패킷의 prefix '/localhost/example' 아래에 이름이없는 경우 유효성 검사기는 첫 번째 규칙을 건너 뛰고 두 번째 규칙을 적용합니다. 두 번째 규칙은 다른 모든 데이터 패킷이 계층적 정책을 사용하여 유효성을 검사해야 함을 나타냅니다 (데이터 이름은 인증서 이름의 ID 부분에 접두사이거나 동일해야 함). 예제 구성은 모든 인증서 체인이 "testbed-trust-anchor.cert" 파일에 정의 된 인증서에서 루트되어야 함을 정의합니다.

### Rules in general

규칙에는 **id**, **for**, **filter** 및 **checker** 의 네 가지 속성이 있습니다.

**id** 속성은 구성 파일에서 규칙을 고유하게 식별합니다. 고유한 규칙에 모든 이름을 지정할 수 있습니다 (예: "Simple Rule", "Testbed Validation Rule"). 규칙에는 **id** 속성이 하나만 있어야 합니다.

규칙은 데이터 패킷 또는 관심 패킷의 유효성을 검사하는 데 사용됩니다. 이 정보는 **for** 속성에 지정되며 **data** 또는 **interest** 일 수 있습니다. 규칙에는 정확히 하나의 **for** 속성이 있어야 합니다.

**filter** 속성은 규칙으로 확인할 수있는 패킷을 추가로 제한합니다. 필터 속성은 규칙에 필요하지 않습니다. 생략하면 규칙은 전달 된 모든 패킷을 캡처합니다. 규칙에는 여러 필터가 포함될 수 있습니다. 이 경우 모든 필터가 충족되는 경우에만 규칙에 의해 패킷이 캡처됩니다.

> Note
>
> 주의: 모든 필터를 충족하는 패킷은 유효하지 않을 수 있습니다.

**checker** 속성은 일치하는 패킷이 유효한 패킷으로 처리되기 위해 충족해야하는 조건을 정의합니다. 규칙에는 **checker** 속성이 하나 이상 있어야합니다. 패킷은 적어도 하나의 체커를 통과 할 수있는 경우 유효한 것으로 간주되고 어떤 체커도 통과 할 수없는 경우 유효하지 않은 것으로 처리됩니다.

### Filter Property

필터에는 **type** 속성과 유형별 속성이 있습니다. 규칙에 둘 이상의 필터가 포함될 수 있지만 각 유형에 대해 최대 하나의 필터가 있을 수 있습니다.

현재는 패킷 이름 필터만 정의되어 있습니다.

#### Name Filter

패킷 이름에 대한 조건을 표현하는 방법에는 두 가지가 있습니다.

- 패킷 이름과 지정된 이름 사이의 관계
- NDN 정규식 일치

**Name and Relation**

첫 번째 경우 **name** 및 **relation** 이라는 두 가지 속성이 더 필요합니다. **name** 에 패킷 이름과 **relation** 이 있으면 패킷이 조건을 충족 할 수 있습니다. **equal**, **is-prefix-of**, **is-strict-prefix-of** 의 세 가지 유형의 **relation** 이 정의되었습니다. 예를 들어, 필터

```
filter
{
  type name
  name /localhost/example
  relation equal
}
```

정확한 이름이 `/localhost/example` 인 패킷만 캡처합니다.

필터

```
filter
{
  type name
  name /localhost/example
  relation is-prefix-of
}
```

이름이 `/localhost/example` 또는 `/localhost/example/data` 인 패킷을 캡처하지만 이름이 `/localhost/another_example` 인 패킷은 캡처하지 않습니다. 그리고 필터

```
filter
{
  type name
  name /localhost/example
  relation is-strict-prefix-of
}
```

이름이 `/localhost/example/data` 인 패킷은 캡처하지만 이름이 `/localhost/example` 인 패킷은 캡처하지 않습니다.

**NDN Regular Expression Match**

두 번째 방법은 패킷과 일치 할 수있는 NDN Regular Expression 을 지정하는 것입니다. 이 경우 하나의 속성 정규식 만 필요합니다. 예를 들어, 필터

```
filter
{
  type name
  regex ^<>*<KEY><><><>$
}
```

모든 인증서를 캡처합니다.

### Checker Property

규칙의 모든 필터를 전달하는 것은 규칙을 사용하여 패킷을 확인할 수 있음을 나타낼 뿐이며 반드시 패킷이 유효 함을 의미하지는 않습니다. 패킷의 유효성은 유효한 패킷이 충족해야하는 조건을 정의하는 **checker** 속성에 의해 결정됩니다.

**filter** 와 마찬가지로 **checker** 에는 **type** 속성이 있습니다. 두 가지 유형의 체커를 정의했습니다.

- **customized** 는 특정 요구 사항에 따라 조건을 맞춤 설정할 수있는 검사기입니다.
- **hierarchical** 은 사전 정의 된 계층적 신뢰 모델이 있는 검사기입니다.

#### Customized Checker

맞춤 검사 도구에는 **sig-type**, **key-locator**의 두 가지 속성이 필요합니다. 둘 다 정확히 한 번 나타나야하며 패킷의 `SignatureInfo` 와 관련이 있습니다.

```
checker
{
  type customized
  sig-type ...
  key-locator
  {
    ...
  }
}
```

**sig-type** 속성은 허용되는 서명 유형을 지정하며 **rsa-sha256**, **ecdsa-sha256** (강력한 서명 유형) 또는 **sha256** (약한 서명 유형) 일 수 있습니다. sig-type 이 sha256 이면 **key-locator** 는 무시되고 유효성 검사기는 패킷의 다이제스트를 계산하여 `SignatureValue` 에있는 것과 비교합니다. sig-type 이 rsa-sha256 또는 ecdsa-sha256 인 경우 **key-locator** 를 사용하여 검사기를 추가로 사용자 지정해야 합니다.

**key-locator** 속성은 `KeyLocator` 의 조건을 지정합니다. **key-locator** 속성이 지정된 경우 `SignatureInfo` 에 `KeyLocator` 필드가 있어야 합니다. **key-locator** 속성은 **naem**: 한 가지 유형만 지원합니다.

```
key-locator
{
  type name
  ...
}
```

이 키 로케이터 속성은 서명 키의 인증서 이름에 대한 조건을 지정합니다. 조건은 이름에 관한 것이므로 이름 필터와 동일한 방식으로 지정할 수 있습니다. 예를 들어 검사기는 다음과 같을 수 있습니다.

```
checker
{
  type customized
  sig-type rsa-sha256
  key-locator
  {
    type name
    name /ndn/edu/ucla/yingdi/KEY/1234
    relation equal
  }
}
```

이 검사기 속성을 사용하려면 패킷에 `/ndn/edu/ucla/yingdi/1234` 키로 확인할 수 있는 `rsa-sha256` 서명이 있어야 합니다.

`KeyLocator` 이름 (이름 및 정규식)에 조건을 표현하는 두 가지 방법 외에도 패킷 이름에서 추출한 정보를 사용하여 `KeyLocator` 이름을 더 제한 할 수 있습니다. 이 세 번째 유형의 조건은 **hyper-relation** 속성을 통해 표현됩니다. **hyper-relation** 속성은 다음 세 부분으로 구성됩니다.

- 패킷 이름에서 정보를 추출하는 NDN 정규식
- `KeyLocator` 이름에서 정보를 추출하는 NDN 정규 표현식
- `KeyLocator` 이름에서 추출한 부분과 패킷 이름에서 추출한 부분과의 관계

예를들어, 검사기:

```
checker
{
  type customized
  sig-type rsa-sha256
  key-locator
  {
    type name
    hyper-relation
    {
      k-regex ^(<>*)<KEY><>$
      k-expand \\1
      h-relation is-prefix-of
      p-regex ^(<>*)$
      p-expand \\1

    }
  }
}
```

패킷 이름은 `KeyLocator` 이름의 해당 네임 스페이스 (ID 부분) 아래에 있어야 합니다.

#### Hierarchical Checker

이름에서 알 수 있듯이 계층적 검사기는 패킷 이름이 패킷 서명자의 네임 스페이스 아래에 있어야합니다. 계층적 검사기:

```
checker
{
  type hierarchical
  sig-type rsa-sha256
}
```

사용자 정의 검사기와 동일합니다.

```
checker
{
  type customized
  sig-type rsa-sha256
  key-locator
  {
    type name
    hyper-relation
    {
      k-regex ^(<>*)<KEY><>$
      k-expand \\1
      h-relation is-prefix-of
      p-regex ^(<>*)$
      p-expand \\1
    }
  }
}
```

### Trust Anchors

**trust-anchor** 는 패킷의 유효성을 올바르게 확인하는 데 필요한 옵션입니다. 구성 파일에는 하나 이상의 트러스트 앵커가 포함될 수 있으며 트러스트 앵커의 순서는 중요하지 않습니다. trust-anchor 의 구조는 다음과 같습니다.

```
trust-anchor
{
  type file
  file-name "trusted-signer.cert"
}
trust-anchor
{
  type base64
  base64-string "Bv0DGwdG...amHFvHIMDw=="
}
```

trust-anchor 디렉토리를 지정할 수도 있습니다. 이 디렉토리 아래의 모든 인증서는 정적 신뢰 앵커로 간주됩니다. 예를 들어 모든 트러스트 앵커가 `/usr/local/etc/ndn/keys` 에 있는 경우입니다.

```
trust-anchor
{
  type dir
  dir /usr/local/etc/ndn/keys
}
```

디렉터리 아래의 인증서가 런타임 중에 변경 될 수있는 경우 다음과 같이 새로 고침 기간을 설정할 수 있습니다.

```
trust-anchor
{
  type dir
  dir /usr/local/etc/ndn/keys
  refresh 1h ; refresh certificates every hour, other units include m (for minutes) and s (for seconds)
}
```

특별한 신뢰 앵커 **any** 도 있습니다. 이러한 신뢰 앵커가 구성 파일에 정의되어있는 한 패킷 유효성 검사는 꺼집니다.

> Note
>
> 주의: 이러한 유형의 트러스트 앵커는 위험합니다. 패킷 유효성 검사를 일시적으로 비활성화하려는 경우에만 사용해야 합니다 (예: 코드 디버깅, 데모 빌드)

```
trust-anchor
{
  type any
}
```

### Example Configuration For NLSR

NLSR의 신뢰 모델은 반계층 적입니다. 인증서 서명 계층의 예는 다음과 같습니다.

```
                                 root
                                  |
                   +--------------+---------------+
                 site1                          site2
                   |                              |
         +---------+---------+                    +
      operator1           operator2            operator3
         |                   |                    |
   +-----+-----+        +----+-----+        +-----+-----+--------+
router1     router2  router3    router4  router5     router6  router7
   |           |        |          |        |           |        |
   +           +        +          +        +           +        +
 NLSR        NSLR     NSLR       NSLR     NSLR        NSLR     NSLR
```

그러나 엔터티 이름은 서명 계층을 따르지 않을 수 있습니다. 예를 들면 다음과 같습니다.

|Entity|Identity name and examples|
|:---|:---|
|root|`/<network>` <br> Identity example: `/ndn` </br> <br> Certificate name example: `/ndn/KEY/1/%00/%01` </br>|
|site|`/<network>/<site>` <br> Identity example: `/ndn/edu/ucla` </br> <br> Certificate name example: `/ndn/edu/ucla/KEY/2/%00/%01` </br>|
|operator|`/<network>/<site>/%C1.O.N./<operator-id>` <br> Identity example: `/ndn/edu/ucla/%C1.O.N./op1` </br> <br> Certificate name example: `/ndn/edu/ucla/%C1.O.N./op1/KEY/3/%00/%01` </br>|
|router|`/<network>/<site>/%C1.O.R./<router-id>` <br> Identity example: `/ndn/edu/ucla/%C1.O.R./rt1` </br> <br> Certificate name example: `/ndn/edu/ucla/%C1.O.R./rt1/KEY/4/%00/%01` </br>|
|NLSR|`/<network>/<site>/%C1.O.R./<router-id>/NLSR` <br> Identity example: `/ndn/edu/ucla/%C1.O.R./rt1/NLSR` </br> <br> Certificate name example: `/ndn/edu/ucla/%C1.O.R./rt1/NLSR/KEY/5/%00/%01` </br>|

일반적인 NLSR 데이터 이름이 `/ndn/edu/ucla/%C1.O.R./rt1/NLSR/LSA/LSType.1/%01` 이라고 가정합니다. 그런 다음 명명 계층 구조의 예외는 "operator-router" 입니다. 따라서 세 가지 규칙으로 구성 파일을 작성할 수 있습니다. 첫 번째는 일반 NLSR 데이터를 캡처하는 사용자 지정 규칙입니다. 두 번째는 계층 (연산자-> 라우터) 의 예외 사례를 처리하는 사용자 지정 규칙입니다. 마지막은 계층 구조의 일반적인 경우를 처리하는 계층적 규칙입니다.

NLSR 데이터 패킷이 가장 자주 확인되기 때문에 NLSR 데이터 규칙을 첫 번째로 적용했습니다. 계층 적 예외 규칙은 마지막 규칙보다 더 구체적이기 때문에 두 번째 규칙에 적용됩니다.

다음은 구성 파일입니다.

```cpp
rule
{
  id "NSLR LSA Rule"
  for data
  filter
  {
    type name
    regex ^<>*<NLSR><LSA><><>$
  }
  checker
  {
    type customized
    sig-type rsa-sha256
    key-locator
    {
      type name
      hyper-relation
      {
        k-regex ^(<>*)<KEY><>$
        k-expand \\1
        h-relation equal
        p-regex ^(<>*)<NLSR><LSA><><>$
        p-expand \\1
      }
    }
  }
}
rule
{
  id "NSLR Hierarchy Exception Rule"
  for data
  filter
  {
    type name
    regex ^<>*<%C1.O.R.><><KEY><><><>$
  }
  checker
  {
    type customized
    sig-type rsa-sha256
    key-locator
    {
      type name
      hyper-relation
      {
        k-regex ^(<>*)<%C1.O.N.><><KEY><>$
        k-expand \\1
        h-relation equal
        p-regex ^(<>*)<%C1.O.R.><><KEY><><><>$
        p-expand \\1
      }
    }
  }
}
rule
{
  id "NSLR Hierarchical Rule"
  for data
  filter
  {
    type name
    regex ^<>*<KEY><><><>$
  }
  checker
  {
    type hierarchical
    sig-type rsa-sha256
  }
}
trust-anchor
{
  type file
  file-name "testbed-trust-anchor.cert"
}
```

### Example Configuration For NFD RIB Management

NFD RIB Management 가 유효한 테스트 베드 인증서가 prefix 를 등록하도록 허용한다고 가정하면 구성 파일은 다음과 같이 작성할 수 있습니다.

```cpp
rule
{
  id "RIB Prefix Registration Command Rule"
  for interest                         ; rule for Interests (to validate CommandInterests)
  filter
  {
    type name                          ; condition on interest name (w/o signature)
    regex ^[<localhop><localhost>]<nfd><rib>[<register><unregister>]<><><>$ ; prefix before
                                                                            ; SigInfo & SigValue
  }
  checker
  {
    type customized
    sig-type rsa-sha256                ; interest must have a rsa-sha256 signature
    key-locator
    {
      type name                        ; key locator must be the certificate name of the
                                       ; signing key
      regex ^<>*<KEY><><><>$
    }
  }
  checker
  {
    type customized
    sig-type ecdsa-sha256                ; interest must have a ecdsa-sha256 signature
    key-locator
    {
      type name                        ; key locator must be the certificate name of the
                                       ; signing key
      regex ^<>*<KEY><><><>$
    }
  }
}
rule
{
  id "NDN Testbed Hierarchy Rule"
  for data                             ; rule for Data (to validate NDN certificates)
  filter
  {
    type name                          ; condition on data name
    regex ^<>*<KEY><><><>$
  }
  checker
  {
    type hierarchical                  ; the certificate name of the signing key and
                                       ; the data name must follow the hierarchical model
    sig-type rsa-sha256                ; data must have a rsa-sha256 signature
  }
  checker
  {
    type hierarchical                  ; the certificate name of the signing key and
                                       ; the data name must follow the hierarchical model
    sig-type ecdsa-sha256              ; data must have a ecdsa-sha256 signature
  }
}
trust-anchor
{
  type file
  file-name keys/ndn-testbed-root.ndncert.base64
}
```
