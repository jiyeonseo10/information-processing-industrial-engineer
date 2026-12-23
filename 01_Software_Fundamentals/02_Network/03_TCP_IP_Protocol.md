# 03. TCP/IP 프로토콜 (TCP/IP Protocol)

## 1. TCP/IP의 개념

- TCP(Transmission Control Protocol)
- IP(Internet Protocol)
- 인터넷 통신을 위한 기본 프로토콜 집합이다.
- 서로 다른 기종의 컴퓨터 간 데이터 통신을 지원한다.
- TCP, IP뿐만 아니라 UDP, ARP, RARP, ICMP 등의 관련 프로토콜을 포함한다.

## 2. TCP/IP 4계층의 구성

| TCP/IP 계층 | 대응하는 OSI 계층 | 관련 프로토콜 및 규격 |
|---|---|---|
| 응용 계층 | 응용, 표현, 세션 | HTTP, FTP, SMTP, TELNET, IMAP |
| 전송 계층 | 전송 | TCP, UDP |
| 인터넷 계층 | 네트워크 | IP, ARP, RARP, ICMP, IGMP |
| 네트워크 액세스 계층 | 데이터 링크, 물리 | Ethernet, RS-232, V.35, FDDI |

### 계층 순서

- 하위 → 상위: 네트워크 액세스 → 인터넷 → 전송 → 응용
- 암기: 네인터응

## 3. TCP(Transmission Control Protocol)

### 3-1. 특징

- 연결 지향형 프로토콜
- 신뢰성 있는 데이터 전송
- 종단 간 데이터 전송
- 오류 제어, 흐름 제어, 혼잡 제어
- 데이터 재전송 및 순서 보장
- 전이중(Full Duplex) 통신
- 바이트 스트림 방식
- UDP보다 오버헤드가 크다.

### 3-2. 대표 서비스

- FTP
- SSH
- TELNET
- HTTP
- SMTP
- POP3
- IMAP

### 3-3. TCP 헤더 구조

- 기본 크기: 20Byte
- 최대 크기: 60Byte

| 필드 | 크기 | 기능 |
|---|---|---|
| Source Port | 16bit | 출발지 포트 번호 |
| Destination Port | 16bit | 목적지 포트 번호 |
| Sequence Number | 32bit | 데이터 순서 번호 |
| Acknowledgement Number | 32bit | 다음에 수신할 순서 번호 |
| Data Offset | 4bit | TCP 헤더 길이 |
| Reserved | 가변적인 정의 | 예약 영역 |
| Flags | 제어 비트 | 연결 및 데이터 전송 제어 |
| Window Size | 16bit | 수신 가능한 데이터의 양 |
| Checksum | 16bit | 헤더와 데이터 오류 검출 |
| Urgent Pointer | 16bit | 긴급 데이터 위치 지정 |
| Options | 가변 | 추가 기능 |
| Padding | 가변 | 헤더 길이 조정 |

※ 교재에서는 예약 영역 6비트와 기본 제어 플래그 6개를 기준으로 설명한다.

### 3-4. TCP 제어 플래그

| 플래그 | 영문 명칭 | 기능 |
|---|---|---|
| SYN | Synchronize | 연결 설정 및 순서 번호 동기화 |
| ACK | Acknowledgement | 수신 확인 번호의 유효성 표시 |
| FIN | Finish | 정상적인 연결 종료 |
| RST | Reset | 강제 연결 초기화 및 종료 |
| PSH | Push | 데이터를 응용 프로그램에 신속하게 전달 |
| URG | Urgent | 긴급 포인터의 유효성 표시 |

### 3-5. 3-Way Handshake

TCP 연결을 설정하는 과정이다.

1. 클라이언트 → 서버: SYN
2. 서버 → 클라이언트: SYN + ACK
3. 클라이언트 → 서버: ACK

### 3-6. 4-Way Handshake

TCP 연결을 정상적으로 종료하는 일반적인 과정이다.

1. 연결 종료 요청: FIN
2. 상대방의 확인: ACK
3. 상대방의 연결 종료 요청: FIN
4. 최종 확인: ACK

## 4. UDP(User Datagram Protocol)

### 4-1. 특징

- 비연결형 프로토콜
- 데이터그램 방식
- 데이터 전달 및 순서를 보장하지 않는다.
- 자체적인 수신 확인 및 재전송 기능이 없다.
- 흐름 제어 및 혼잡 제어 기능이 없다.
- 오버헤드가 적다.
- 실시간 데이터 전송에 적합하다.
- 유니캐스트, 멀티캐스트, IPv4 브로드캐스트에 사용 가능하다.

### 4-2. 대표 서비스

- DNS
- SNMP
- TFTP
- NFS
- NetBIOS
- 인터넷 게임 및 실시간 방송

※ 일부 서비스는 기능과 환경에 따라 TCP도 사용한다.

### 4-3. UDP 헤더 구조

- 고정 크기: 8Byte
- 4개의 16비트 필드로 구성된다.

| 필드 | 크기 | 기능 |
|---|---|---|
| Source Port | 16bit | 출발지 포트 번호 |
| Destination Port | 16bit | 목적지 포트 번호 |
| Length | 16bit | UDP 헤더와 데이터 전체 길이 |
| Checksum | 16bit | 오류 검출 |

## 5. TCP와 UDP 비교

| 구분 | TCP | UDP |
|---|---|---|
| 계층 | 전송 계층 | 전송 계층 |
| 연결 방식 | 연결 지향형 | 비연결형 |
| 신뢰성 | 신뢰성 있는 전송 | 전달 보장 없음 |
| 순서 보장 | O | X |
| 수신 확인 | O | X |
| 재전송 | O | X |
| 흐름 제어 | O | X |
| 혼잡 제어 | O | X |
| 오류 검출 | 체크섬 | 체크섬 사용 가능 |
| 전송 방식 | 스트림 | 데이터그램 |
| 오버헤드 | 큼 | 작음 |
| 기본 헤더 | 20Byte | 8Byte |
| 주요 용도 | 신뢰성이 중요한 통신 | 실시간 통신 |

※ UDP도 양방향 통신이 가능하다. UDP 자체에는 오류 복구 및 재전송 기능이 없지만 체크섬을 통한 오류 검출을 지원한다.

## 6. IP(Internet Protocol)

### 6-1. 특징

- 인터넷 계층에 해당한다.
- 논리적 주소인 IP 주소를 사용한다.
- 패킷 전달 및 경로 설정에 사용된다.
- 비연결형 데이터그램 프로토콜이다.
- 각 데이터그램은 독립적으로 처리된다.
- 패킷의 도착 순서 및 전달을 보장하지 않는다.

### 6-2. IPv4 헤더 구조

- 기본 헤더 크기: 20Byte
- 최대 헤더 크기: 60Byte

| 필드 | 크기 | 기능 |
|---|---|---|
| Version | 4bit | IP 버전 |
| IHL | 4bit | IP 헤더 길이 |
| Type of Service | 8bit | 서비스 유형 |
| Total Length | 16bit | 헤더와 데이터 전체 길이 |
| Identification | 16bit | 단편화된 패킷 식별 |
| Flags | 3bit | 단편화 제어 |
| Fragment Offset | 13bit | 단편의 상대적 위치 |
| TTL | 8bit | 패킷 수명 제한 |
| Protocol | 8bit | 상위 프로토콜 식별 |
| Header Checksum | 16bit | IP 헤더 오류 검출 |
| Source IP | 32bit | 출발지 IP 주소 |
| Destination IP | 32bit | 목적지 IP 주소 |
| Options | 가변 | 추가 기능 |
| Padding | 가변 | 헤더 길이를 32비트의 배수로 조정 |

### 6-3. IHL(Internet Header Length)

- IPv4 헤더의 길이를 4바이트 단위로 표현한다.
- 실제 헤더 길이 = IHL × 4Byte

| IHL 값 | 실제 헤더 크기 |
|---|---|
| 5 | 20Byte |
| 6 | 24Byte |
| 7 | 28Byte |
| 8 | 32Byte |
| 9 | 36Byte |
| 15 | 60Byte |

### 6-4. 단편화(Fragmentation)

| 필드 | 기능 |
|---|---|
| Identification | 같은 원본에서 분할된 패킷 식별 |
| DF(Don't Fragment) | 단편화 금지 여부 |
| MF(More Fragments) | 추가 단편 존재 여부 |
| Fragment Offset | 원본 데이터에서 단편의 위치 |

- Fragment Offset은 13비트이다.
- 단편의 위치는 8바이트 단위로 표현한다.

### 6-5. TTL(Time To Live)

- 패킷이 네트워크에서 무한히 순환하는 것을 방지한다.
- 라우터를 통과할 때마다 일반적으로 1씩 감소한다.
- TTL이 0이 되면 패킷을 폐기한다.
- 패킷을 폐기한 라우터는 일반적으로 ICMP Time Exceeded 메시지를 송신 측에 전달한다.

### 6-6. 체크섬 비교

| 구분 | 오류 검출 범위 |
|---|---|
| TCP Checksum | 헤더 및 데이터 |
| UDP Checksum | 헤더 및 데이터 |
| IPv4 Header Checksum | 헤더만 검출 |

## 7. 인터넷 계층의 주요 프로토콜

### 7-1. ARP(Address Resolution Protocol)

- 주소 결정 프로토콜
- IP 주소를 이용하여 MAC 주소를 알아낸다.
- 논리적 주소 → 물리적 주소

### 7-2. RARP(Reverse Address Resolution Protocol)

- 역주소 결정 프로토콜
- MAC 주소를 이용하여 IP 주소를 알아낸다.
- 물리적 주소 → 논리적 주소

### 7-3. ICMP(Internet Control Message Protocol)

- 인터넷 제어 메시지 프로토콜
- IP 패킷의 전송 오류 정보를 전달한다.
- 네트워크 상태를 진단한다.
- 대표 명령어: ping

### 7-4. IGMP(Internet Group Management Protocol)

- 인터넷 그룹 관리 프로토콜
- IPv4 멀티캐스트 그룹을 관리한다.
- 멀티캐스트 그룹의 가입 및 탈퇴에 사용된다.

## 8. 계층별 상위 프로토콜 지시자

| OSI 계층 | 지시자 |
|---|---|
| 4계층 전송 계층 | Port Number |
| 3계층 네트워크 계층 | Protocol Number |
| 2계층 데이터 링크 계층 | EtherType |

### 8-1. 주요 포트 번호(Port Number)

| 프로토콜 | 포트 번호 | 기능 |
|---|---|---|
| FTP | TCP 20 | 능동 모드 데이터 전송 |
| FTP | TCP 21 | 제어 및 접속 |
| SSH | TCP 22 | 암호화된 원격 접속 |
| TELNET | TCP 23 | 원격 접속 |
| SMTP | TCP 25 | 이메일 송신 |
| DNS | TCP/UDP 53 | 도메인 이름 해석 |
| DHCP | UDP 67, 68 | IP 주소 자동 할당 |
| TFTP | UDP 69 | 간단한 파일 전송 |
| HTTP | TCP 80 | 웹 서비스 |
| POP3 | TCP 110 | 이메일 수신 |
| IMAP | TCP 143 | 이메일 관리 및 동기화 |
| SNMP | UDP 161, 162 | 네트워크 관리 |
| HTTPS | TCP 443 | 암호화된 웹 서비스 |

### 8-2. 프로토콜 번호(Protocol Number)

| 번호 | 프로토콜 |
|---|---|
| 1 | ICMP |
| 2 | IGMP |
| 6 | TCP |
| 17 | UDP |
| 58 | ICMPv6 |

### 8-3. EtherType

| EtherType | 프로토콜 |
|---|---|
| 0x0800 | IPv4 |
| 0x86DD | IPv6 |
| 0x0806 | ARP |
| 0x8035 | RARP |

## 9. 계층별 헤더 정보

| 계층 | 주요 헤더 정보 |
|---|---|
| 전송 계층 | 출발지 및 목적지 포트 번호, 순서 번호, 수신 확인 번호 |
| 네트워크 계층 | 출발지 및 목적지 IP 주소, 프로토콜 번호, TTL |
| 데이터 링크 계층 | 출발지 및 목적지 MAC 주소, EtherType |
