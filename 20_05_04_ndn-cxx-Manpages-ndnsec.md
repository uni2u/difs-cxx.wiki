## ndnsec-list

### Synopsis

**ndnsec-list [-h] [-k|-c]**

### Description

**ndnsec-list** 는 ID, 키, 인증서와 같이 **PIB (Public Information Base)** 에 저장된 모든 항목의 이름을 주어진 세분성 수준까지 인쇄합니다. 기본적으로 ID 이름 만 표시됩니다. 기본 엔티티는 이름 앞에 "*" 가 표시됩니다.

예를들면:

```
$ ndnsec list
* /ndn/edu/ucla/cs/yingdi
  /ndn/test/cathy
  /ndn/test/bob
  /ndn/test/alice
```

### Options

**-k, --key**
- 각 ID 에 대한 키 이름을 표시합니다. 앞에 "*" 가 있는 키 이름이 해당 ID 의 기본 키 이름입니다.

**-c, --cert**
- 각 키에 대한 인증서 이름을 표시합니다. 앞에 "*" 가 있는 인증서 이름이 해당 키의 기본 인증서 이름입니다.

### Example

PIB 의 모든 키 이름을 표시합니다.

```
$ ndnsec-list -k
* /ndn/edu/ucla/cs/yingdi
  +->* /ndn/edu/ucla/cs/yingdi/ksk-1397247318867
  +->  /ndn/edu/ucla/cs/yingdi/ksk-1393811874052

  /ndn/test/cathy
  +->* /ndn/test/cathy/ksk-1394129695418

  /ndn/test/bob
  +->* /ndn/test/bob/ksk-1394129695308

  /ndn/test/alice
  +->* /ndn/test/alice/ksk-1394129695025
```

PIB 의 모든 인증서 이름을 표시합니다.

```
$ ndnsec-list -c
* /ndn/edu/ucla/cs/yingdi
  +->* /ndn/edu/ucla/cs/yingdi/ksk-1397247318867
       +->* /ndn/edu/ucla/cs/yingdi/KEY/ksk-1397247318867/ID-CERT/%00%00%01ERn%1B%BE
  +->  /ndn/edu/ucla/cs/yingdi/ksk-1393811874052
       +->* /ndn/edu/ucla/cs/yingdi/KEY/ksk-1393811874052/ID-CERT/%FD%01D%85%A9a%DD

  /ndn/test/cathy
  +->* /ndn/test/cathy/ksk-1394129695418
       +->* /ndn/test/KEY/cathy/ksk-1394129695418/ID-CERT/%FD%01D%98%9A%F3J

  /ndn/test/bob
  +->* /ndn/test/bob/ksk-1394129695308
       +->* /ndn/test/KEY/bob/ksk-1394129695308/ID-CERT/%FD%01D%98%9A%F2%AE

  /ndn/test/alice
  +->* /ndn/test/alice/ksk-1394129695025
       +->* /ndn/test/KEY/alice/ksk-1394129695025/ID-CERT/%FD%01D%98%9A%F2%3F
```