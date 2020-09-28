## Export/Import Credentials

때로는 한 컴퓨터에서 자격 증명 (예: 인증서 및 개인 키)을 내보내고 다른 컴퓨터로 가져와야 할 수도 있습니다. 이를 위해서는 민감한 정보를 위한 보안 컨테이너가 필요합니다. NDN 인증서 (버전 2.0)와 PKCS#8 형식으로 암호화 된 해당 개인 키를 모두 포함하는 **SafeBag** 를 정의합니다.

**SafeBag** 의 형식은 다음과 같이 정의됩니다:

```
SafeBag = SAFE-BAG-TYPE TLV-LENGTH
            CertificateV2   ; a data packet following certificate format spec
            EncryptedKeyBag

EncryptedKeyBag = ENCRYPTED-KEY-BAG-TYPE TLV-LENGTH
                    *OCTET ; private key encrypted in PKCS#8 format
```

모든 TLV-TYPE 코드는 애플리케이션에 따라 다릅니다:

|TLV-TYPE|Assigned number (decimal)|Assigned number (hexadecimal)|
|:---|:---|:---|
|SafeBag|128|0x80|
|EncryptedKeyBag|129|0x81|