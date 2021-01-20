이 문서는 connect6_protocol 라이브러리에 탑재된 모듈들을 설명한 문서이다.

# (구조체) 자료형 및 상수

## Constants

각각 프로토콜 헤더 크기, 헤더에 들어가는 버전 필드 값 (0), 이름의 최대 길이 (바이트 단위), 그리고 육목 판의 크기를 의미한다.

```c++
#define PROTOCOL_HEADER_SIZE 4
#define PROTOCOL_VER 0
#define MAX_NAME_LENGTH 100
#define BOARD_SIZE 19
```

## Enums

### ProtocolType

프로토콜 Type 목록. 각각 0부터 순서대로 번호가 부여된다.

```c++
enum ProtocolType {
    GAME_START,
    PUT,
    TURN,
    GAME_OVER,
    ERROR,
    TIMEOUT,
    GAME_DISCARD
};
```

### ErrorType

오류 코드 목록. 각각 0부터 순서대로 번호가 부여된다.

```c++
enum ErrorType {
    ERROR_SERVER_INTERNAL_ERROR,
    ERROR_PROTOCOL_NOT_VALID,
    ERROR_EXCEED_COORDINATE_RANGE,
    ERROR_GAME_NOT_STARTED,
    ERROR_EXCEED_CAPACITY,
    ERROR_EXCEED_NAME_LENGTH,
    ERROR_OTHER_PLAYER_DISCONNECTED,
    ERROR_MISUSE_FUNCTION = 0xFF
};
```

## 프로토콜 헤더 및 데이터 필드

### Header

프로토콜 기본 골격을 저장하는 자료형. 각각 1 바이트씩 version, type 등이 저장되어 있다.

```c++
struct Connect6ProtocolHdr {
    uint8_t version;
    uint8_t type;
    uint8_t player_num;
    uint8_t data_length;
};
```

### GAME_START Data Field

각 멤버 변수는 ReqResFlag, NameLength, Name이 있다.

Name의 길이인 MAX_NAME_LENGTH는 100 (바이트) (NULL 문자 포함)으로 설정되어 있다.

```c++
struct GameStartData {
    uint8_t req_res_flag;
    uint8_t name_length;
    char name[MAX_NAME_LENGTH];
};
```

### PUT or TURN Data Field

PUT에서도 사용할 수 있고, TURN에서도 사용할 수 있는 데이터 필드이다.

각 멤버 변수는 CoordNum과 x, y 좌표를 의미한다.

xy는 짝수 index에 x좌표, 홀수 index에 y좌표가 차례로 저장된다.

(즉 첫 번째 돌의 좌표는 (xy[0], xy[1]), 두 번째 돌의 좌표는 (xy[2], xy[3])을 의미한다.)

```c++
struct PutTurnData {
    uint8_t coord_num;
    uint8_t xy[2*2];
};
```

### GAME_OVER Data Field

각 멤버 변수는 Result, CoordNum, 그리고 x, y좌표이다.

xy는 짝수 index에 x좌표, 홀수 index에 y좌표가 차례로 저장된다.

```c++
struct GameOverData {
    uint8_t result;
    uint8_t coord_num;
    uint8_t xy[2*6];
};
```

# 함수 (메서드)

## Parsing (payload -> struct)

파싱 함수들은 TCP payload를 육목 프로토콜에 맞춰서 구조체로 변환하는 함수이다.

### 헤더 파싱

```c++
uint8_t hdr_parsing(
 const unsigned char *payload,
 size_t payload_size,
 struct Connect6ProtocolHdr *header
);
```

payload와 그 사이즈 (payload를 읽을 수 있는 최대 허용 크기)를 입력받고, Connect6ProtocolHdr 타입의 header를 출력한다.

payload는 육목 프로토콜 헤더의 시작 위치 주소이어야 한다.

파싱이 성공적으로 처리됐으면 0, 나머지 값은 파싱 결과에 따른 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### GAME_START 데이터 파싱

```c++
uint8_t game_start_data_parsing(
 const unsigned char *data_payload,
 size_t data_payload_size,
 struct GameStartData *data
);
```

data payload와 그 사이즈 (data_payload를 읽을 수 있는 최대 허용 크기)를 입력받고, GameStartData 타입의 data를 출력한다.

data_payload는 헤더 다음에 정의된 data 필드의 시작 위치 주소이어야 한다. (data_payload == payload + PROTOCOL_HEADER_SIZE)

파싱이 성공적으로 처리됐으면 0, 나머지 값은 파싱 결과에 따른 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### PUT 혹은 TURN 데이터 파싱

```c++
uint8_t put_turn_data_parsing(
 const unsigned char *data_payload,
 size_t data_payload_size,
 struct PutTurnData *data
);
```

data payload와 그 사이즈 (data_payload를 읽을 수 있는 최대 허용 크기)를 입력받고, PutTurnData 타입의 data를 출력한다.

data_payload는 헤더 다음에 정의된 data 필드의 시작 위치 주소이어야 한다. (data_payload == payload + PROTOCOL_HEADER_SIZE)

파싱이 성공적으로 처리됐으면 0, 나머지 값은 파싱 결과에 따른 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### GAME_OVER 데이터 파싱

```c++
uint8_t game_over_data_parsing(
 const unsigned char *data_payload,
 size_t data_payload_size,
 struct GameOverData *data
);
```

data payload와 그 사이즈 (data_payload를 읽을 수 있는 최대 허용 크기)를 입력받고, GameOverData 타입의 data를 출력한다.

data_payload는 헤더 다음에 정의된 data 필드의 시작 위치 주소이어야 한다. (data_payload == payload + PROTOCOL_HEADER_SIZE)

파싱이 성공적으로 처리됐으면 0, 나머지 값은 파싱 결과에 따른 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### ERROR 데이터 파싱

```c++
uint8_t error_data_parsing(
 const unsigned char *data_payload,
 size_t data_payload_size,
 uint8_t *error_type
);
```

data payload와 그 사이즈 (data_payload를 읽을 수 있는 최대 허용 크기)를 입력받고, error_type를 출력한다.

data_payload는 헤더 다음에 정의된 data 필드의 시작 위치 주소이어야 한다. (data_payload == payload + PROTOCOL_HEADER_SIZE)

파싱이 성공적으로 처리됐으면 0, 나머지 값은 파싱 결과에 따른 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

## Payload 변환 함수

전송을 위해 data를 payload로 변환하는 함수로, Parsing의 역함수로 생각하면 된다.

### GAME_START

```c++
uint8_t make_game_start_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num,
 const struct GameStartData data
);
```

player_num으로 플레이어 번호를 입력받고, GAME_START data 필드를 입력받아, 네트워크로 전송 가능한 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

플레이어 번호가 정해지지 않았다면 player_num은 0으로 처리한다.

### PUT

```c++
uint8_t make_put_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num,
 const struct PutTurnData data
);
```

player_num으로 플레이어 번호를 입력받고, PUT data 필드를 입력받아, 네트워크로 전송 가능한 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### TURN

```c++
uint8_t make_turn_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num,
 const struct PutTurnData data
);
```

player_num으로 플레이어 번호를 입력받고, TURN data 필드를 입력받아, 네트워크로 전송 가능한 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### GAME_OVER

```c++
uint8_t make_game_over_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num,
 const struct GameOverData data
);
```

player_num으로 플레이어 번호를 입력받고, GAME_OVER data 필드를 입력받아, 네트워크로 전송 가능한 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### ERROR

```c++
uint8_t make_error_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num,
 const uint8_t error_type
);
```

player_num으로 플레이어 번호를 입력받고, ErrorType 값(error_type)을 입력받아, 네트워크로 전송 가능한 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### TIMEOUT

```c++
uint8_t make_timeout_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num
);
```

player_num으로 플레이어 번호를 입력받아, 네트워크로 전송 가능한, TIMEOUT 유형의 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)

### GAME_DISCARD

```c++
uint8_t make_game_discard_payload(
 unsigned char *payload,
 size_t payload_size,
 size_t *payload_len_written,
 const uint8_t player_num
);
```

player_num으로 플레이어 번호를 입력받아, 네트워크로 전송 가능한, GAME_DISCARD 유형의 payload로 출력한다.

payload_size는 payload의 최대 허용 크기를 나타내고, payload_len_written은 payload가 생성된 만큼의 길이를 대입한다.

패킷 제조가 성공적으로 처리됐으면 0, 그렇지 않으면 ErrorType 값을 반환한다. (ERROR_SERVER_INTERNAL_ERROR 제외)