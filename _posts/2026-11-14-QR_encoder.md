---
title: "QR code encoder 웹 서비스 구현"
category: [Web]
toc: true
toc_label: "이 페이지 목차"
---

QR code library를 이용하여 간단히 QR code encoder 웹 서비스를 구현해 보았다.

## 동기
QR code를 생성하는 툴과 라이브러리는 많은데, 회사 기기에서는 [libqrencode](https://github.com/fukuchi/libqrencode) 오픈소스 C 라이브러리를 사용하여 QR 코드를 생성하고 있다.  
그런데 이 QR code를 실제 기기를 이용하지 않고도, 원하는 텍스트로 미리 보기를 할 필요가 생겼다. 그래서 간단히 파이썬으로 이 라이브러리를 이용하여 로컬 터미널 환경 및 웹 서비스로 입력한 텍스트의 QR code를 확인할 수 있도록 구현해 보았다.

## QR Code encoding 라이브러리
앞에서 언급했듯이 회사 기기가 [libqrencode](https://github.com/fukuchi/libqrencode) 라이브러리를 사용하므로, 동일한 출력을 얻기 위하여 QR Code 인코딩 라이브러리는 이것을 그대로 사용하였다.  
아래와 같이 사전에 필요한 패키지를 설치한다.
```sh
$ sudo apt install autoconf build-essential libpng-dev libtool pkg-config
```

이제 아래와 같이 소스를 받은 후에 빌드하고 설치한다.
```sh
$ git clone https://github.com/fukuchi/libqrencode.git
$ cd libqrencode/
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
$ sudo ldconfig
```

결과로 아래와 같이 라이브러리가 설치된 것을 확인할 수 있다.
```sh
$ ldconfig -p | grep qrencode
        libqrencode.so.4 (libc6,x86-64) => /usr/local/lib/libqrencode.so.4
        libqrencode.so (libc6,x86-64) => /usr/local/lib/libqrencode.so
```

이후 함께 설치된 **qrencode** 툴을 아래 예와 같이 실행하면, 입력한 텍스트에 해당하는 QR code를 PNG 파일이나 SVG 파일로 얻을 수 있다.
```sh
$ qrencode -o output.png "텍스트"
$ qrencode -t svg -o output.svg "텍스트"
```

## 파이썬으로 qrencode 라이브러리 테스트
웹 서비스를 간단히 파이썬 [FastAPI](https://fastapi.tiangolo.com/)를 사용하여 구현하기로 하였다.  
먼저 파이썬으로 시스템에 설치된 qrencode C 라이브러리를 호출하고 QR code를 출력하는 코드를 아래와 같이 작성해서 테스트 해 볼 수 있다.
```python
#!/usr/bin/env python3

import ctypes
import ctypes.util
import os
import sys

# libqrencode 라이브러리 로딩
lib_path = ctypes.util.find_library("qrencode")
if not lib_path:
    print("Library qrencode is not installed")
    sys.exit(1)
lib = ctypes.CDLL(lib_path, use_errno=True)

# C 함수 프로토타입 정의
# QRcode *QRcode_encodeString(
#     const char *string,
#     int version,
#     QRecLevel level,
#     QRencodeMode hint,
#     int casesensitive
# );
lib.QRcode_encodeString.argtypes = [
    ctypes.c_char_p,
    ctypes.c_int,
    ctypes.c_int,
    ctypes.c_int,
    ctypes.c_int,
]
lib.QRcode_encodeString.restype = ctypes.c_void_p

# QRcode 구조체 정의
class QRcode(ctypes.Structure):
    _fields_ = [
        ("version", ctypes.c_int),
        ("width", ctypes.c_int),
        ("data", ctypes.POINTER(ctypes.c_ubyte)),
    ]

# 입력 아규먼트 검사
if len(sys.argv) < 2:
    print(f'Usage: {sys.argv[0]} "Your text here"')
    sys.exit(1)

# QR 코드 생성
text = sys.argv[1]
text_bytes = text.encode("utf-8")
ptr = lib.QRcode_encodeString(
    text_bytes,
    0,  # 자동 버전 선택
    0,  # QR_ECLEVEL_L
    2,  # QR_MODE_8
    1   # 대소문자 구분
)
if not ptr:
    errno = ctypes.get_errno()
    raise OSError(errno, "QRcode_encodeString() failed")

# QR 코드 데이터 출력
qr = ctypes.cast(ptr, ctypes.POINTER(QRcode)).contents
for y in range(qr.width):
    line = ""
    for x in range(qr.width):
        value = qr.data[y * qr.width + x]
        line += "██" if value & 1 else "  "
    print(line)

# 메모리 해제
lib.QRcode_free.argtypes = [ctypes.c_void_p]
lib.QRcode_free.restype = None
lib.QRcode_free(ptr)
```

이제 아래 예와 실행하면 입력 텍스트에 대한 QA code를 확인할 수 있다.
```sh
$ ./test.py "https://example.com/"

██████████████    ██████    ██      ██████████████
██          ██        ████████  ██  ██          ██
██  ██████  ██    ██████    ██      ██  ██████  ██
██  ██████  ██  ██  ████  ██    ██  ██  ██████  ██
██  ██████  ██  ██  ██  ████    ██  ██  ██████  ██
██          ██    ████      ██      ██          ██
██████████████  ██  ██  ██  ██  ██  ██████████████
                  ██    ██  ██████
████      ██████  ████  ████            ████
██    ██  ██  ████  ██    ██████████  ██████████
  ██        ██  ████  ████████████    ██  ██  ████
      ██      ████  ████    ██  ██  ████  ██    ██
████    ██  ████  ████    ████████  ████        ██
████  ████          ██  ████  ████    ██      ██
██  ██████  ██████  ██    ██████    ████████  ████
██    ██        ██  ██  ██████    ██████  ████  ██
██        ████  ██  ██  ██  ██  ██████████  ██
                ████            ██      ██
██████████████  ████    ██████  ██  ██  ██      ██
██          ██  ████████    ██████      ██      ██
██  ██████  ██    ██  ██      ████████████  ██████
██  ██████  ██    ████  ████    ██████        ████
██  ██████  ██            ██████          ████  ██
██          ██  ██████  ████  ██████  ████      ██
██████████████  ██  ████████    ██  ██    ██    ██

```
{: .qr-output}

<style>
.qr-output pre,
.qr-output pre code {
  line-height: 0.87 !important;
  letter-spacing: 0;
}
</style>

## 웹 서비스로 QR code 출력하기
Claude를 사용하여 이 libqrencode 라이브러리를 이용하여 웹에서 입력 문자열을 실시간으로 QR code로 출력해주는 서비스를 만들어 보았고, 전체 소스를 [QrCodeEncoder](https://github.com/yrpark99/QrCodeEncoder) 저장소에서 올려 놓았다.  
아래와 같이 소스를 받고, 해당 디렉토리로 이동한다.
```sh
$ git clone https://github.com/yrpark99/QrCodeEncoder
$ cd QrCodeEncoder/
```

아래와 같이 빌드한다.
```sh
$ ./scripts/build_libqrencode.sh
```

이제 아래와 같이 필요한 파이썬 패키지를 설치하고 실행시킨다.
```sh
$ python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
$ .venv/bin/uvicorn app.main:app --reload --host 0.0.0.0 --port 8060
```
<br>

나의 경우는 외부에서도 접속할 수 있도록 Oracle VM 인스턴스에서 위 과정을 수행하였다.  
서버가 띄워졌으면 접속해서 문자열을 입력하면 바로 QR code를 얻을 수 있다. 이후 입력 문자열을 변경하면 즉시 QR code가 업데이트된다.  
예를 들어 웹 페이지에서 "https://example.com/"를 입력하면 아래와 같은 SVG 파일을 얻는다.  
<img src="/assets/images/qrcode.svg" style="width: 30%; max-width: 100%; height: auto;">  
<br>

또는 REST API를 이용하여 아래 예와 같이 실행해도 바로 SVG 파일을 얻을 수 있다.
```sh
$ curl -s -X POST http://{서버_IP}/api/encode -H "Content-Type: application/json" -d '{"text":"https://example.com/"}' -o qrcode.svg -D -
```
<br>

참고로 QR code 인코딩시 사용할 파라미터들은 `deploy/qrencoder.env` 파일에서 변경할 수 있고, 아래와 같이 실행하면 현재 QR encoder 서버의 파라미터 정보들이 출력된다.
```sh
$ curl http://{서버_IP}/api/info
```
그런데 Oracle VM 인스턴스는 오랫동안 사용되지 않으면 셧다운될 수 있으므로, 이 파라미터 정보를 얻는 기능을 이용하여 Oracle VM 인스턴스가 셧다운 되지 않도록, crontab에 아래와 같이 추가할 수 있다. (아래 예는 6시간마다 실행)
```sh
0  2,8,14,20 *  *  *  curl http://{서버_IP}/api/info
```

## Wi-Fi 접속 QR 코드
Wi-Fi에 접속하는 QR 코드 문자열의 형식은 다음과 같다. (중괄호 부분은 본인의 Wi-Fi 접속 정보를 기술해야 함)
```properties
WIFI:T:{암호화방식};S:{SSID};P:{비밀번호};H:{Hidden SSID 여부};;
```
위에서 각 의미는 아래와 같다.
- `T`: 암호화 방식 (WPA, WPA2, WEP, nopass 등)
- `S`: SSID(Service Set IDentifier)
- `P`: 비밀번호
- `H`: Hidden SSID 여부 (true, false)

예를 들어 `WIFI:T:WPA2;S:우리집;P:암호;H:false;;` 형태로 입력하면 된다.  
<br>

참고로 종이에 출력하려면 SVG 파일에서 원하면 `width`, `height`로 출력 크기를 지정한 후에 출력할 수 있다. (아래 예는 5cm x 5cm 크기로 지정)
```xml
<svg xmlns="http://www.w3.org/2000/svg" version="1.1" width="50mm" height="50mm" viewBox="0 0 37 37"
```
실제로 나는 이 방법으로 우리집 Wi-Fi 접속 QR 코드를 출력하여 벽에 붙여놓고, 지인 방문시에 QR 코드를 찍으라고 안내하고 있다.
