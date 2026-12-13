---
title: "REA 툴을 이용하여 사내 문서 보안 시스템 역공학 해보기"
category: [AI]
toc: true
toc_label: "이 페이지 목차"
---

REA(Reverse Engineer Anything) 툴을 이용하여 사내 문서 보안 시스템을 역공학(reverse engineering) 해 보았다.  
<br>

최근에 REA의 인기가 뜨거워서, 나도 한 번 사용해 보려다가 평소에 사내 문서 보안 해제가 번거로웠던 점이 떠올라서, 이것을 해결하기 위하여 독립 문서 보안 해제 툴을 구현해 보았다.  
다만, 몇 시간도 안 걸려서 의도한대로 역공학에 성공하였지만, 중요한 보안 사항이라 이 글에서는 의도적으로 자세한 사항과 중요 key는 언급하지 않는다.

## Ghidra 설치
[Ghidra](https://ghidra-sre.org/)는 NSA가 공개한 SRE(Software Reverse Engineering) 툴이다. REA와 연동하여 사용될 수 있고 완전 무료이므로 여기서는 Ghidra를 사용하였다.  
단, Java로 구현되었으므로 사전에 시스템에 권장 JDK 버전이 설치되어 있어야 한다.  
Linux에서는 아래와 같이 설치할 수 있다.
```sh
$ DOWNLOAD_URL=$(curl -s "https://api.github.com/repos/NationalSecurityAgency/ghidra/releases/latest" | jq -r '.assets[].browser_download_url')
$ FILE_NAME=$(curl -s "https://api.github.com/repos/NationalSecurityAgency/ghidra/releases/latest" | jq -r '.assets[].name')
$ wget ${DOWNLOAD_URL}
$ unzip ${FILE_NAME}
```

이후 Linux에서는 (단, GUI 동작되는 환경) 아래와 같이 ghidraRun 파일을 실행하면 GUI 환경에서 Ghidra app이 실행된다.
```sh
$ ./ghidraRun
```
<br>

다만, REA에서는 굳이 GUI 환경에서 Ghidra를 실행시킬 필요가 없이 **headless** 모드로 실행시키므로, Ghidra를 설치한 후에 아래 예와 같이 설치된 경로를 `GHIDRA_INSTALL_DIR` 환경 변수에 설정하면 된다.
```sh
$ export GHIDRA_INSTALL_DIR=/absolute/path/to/ghidra
$ export JAVA_HOME=/absolute/path/to/jdk
```

## REA 소개
[REA(Reverse Engineer Anything)](https://rea.tools/ko/)는 AI를 이용한 리버스 엔지니어링 툴로, AI 코딩 에이전트가 원본 소스 코드 없이 소프트웨어의 동작을 분석할 수 있도록 도와주는 [오픈소스](https://github.com/morluto/rea) 프로젝트이다.  
특히 REA는 MCP(Model Context Protocol) 서버와 에이전트 스킬/플러그인 형태로 연결되어 AI 코딩 에이전트가 바이너리를 분석하고 재구현할 수 있게 도와주는데, 이를 위해 [Ghidra](https://ghidra-sre.org/), [Hopper](https://www.hopperapp.com/), [IDA](https://hex-rays.com/)와 같은 역공학 툴과 연동할 수 있다.  
<br>

REA는 아래와 같이 설치할 수 있다.
```sh
$ npx rea-agents setup
$ sudo npm install --global rea-agents
$ rea
```
이후 아래와 같이 REA를 버전 업데이트 할 수 있다.
```sh
$ rea update
```
<br>

LLM과는 아래 예와 같이 연결할 수 있다.
```sh
$ rea setup --client claude_code codex opencode
```
또는 각각의 LLM에서 수동으로 rea MCP를 추가할 수도 있는데, 예를 들어 Claude Code에서는 아래와 같이 하면 된다.
```sh
$ claude mcp add --scope local rea -- npx -y rea-agents mcp
$ claude mcp list
```
이후 현재 설치된 상태를 아래와 같이 확인할 수 있다.
```sh
$ rea doctor --json
$ rea providers --json
$ rea capabilities --json
```
<br>

아래와 같이 분석을 요청할 수 있다.
```sh
$ rea analyze <path> [options]
```
또는 그냥 Claude Code 등의 코딩 에이젠트에서 분석을 요청하면 REA를 MCP로 연결하여 사용한다.

## 사내 문서 보안 시스템
나의 경우 회사에서 문서 보안 시스템으로 SDS를 사용하고 있는데, 대부분의 경우에 업무 방해 요소가 되어 해당 launcher를 disable 시켜서 사용하고 있다. 다만 이 경우에 문서 보안이 걸린 문서를 보려면 다시 문서 보안을 활성화 시켜야만 볼 수 있다.  
나는 이 경우를 위하여 Windows를 Docker 컨테이너로 실행하고 여기에서는 회사 문서 보안을 활성화 시켜 놓아서, 이 환경에서 문서 보안이 걸린 문서를 보거나, 필요시 문서 보안의 허점을 이용하여 문서 보안을 해제하여 plaintext 파일을 얻는 방식을 사용하고 있었다.  
그런데 이 방식은 시간이 조금 걸리고 번거롭다는 단점이 있었는데, 이번에 REA를 사용하여 문서 보안 시스템이 활성화되지 않은 상태에서, 문서 보안을 해제하는 decrypt 툴을 구현해 보았다.

## SDS decrypt 툴
Claude Code에서 REA를 사용하여 reverse engineering을 한 결과, SDS 시스템의 보안 취약점을 발견할 수 있었고 (모든 문서를 decrypt 할 수 있는 **master key**가 고정되어 있음), 이를 이용하여 아래와 같이 문서 보안이 걸린 문서를 AES decrypt 하는 툴을 파이썬으로 작성할 수 있었다. (아래 파이썬 코드도 Claude Code를 이용하여 작성하였음, 아래에서 **MASTER_KEY** 값은 의도적으로 노출시키지 않음)
```python
#!/usr/bin/env python3

import argparse
import struct
import sys
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

HARDCODED_HEADER_KEY = bytes.fromhex('0b02371668631b4d50776f0957722b78')
DOCUKEY_MARKER = b'ENCDOCUMENTKEY02'  # 언래핑 선두 16Byte 고정 Marker = KEK/상위키 정합 검증
MASTER_KEY = ""

ENC_CHUNK = 1024  # 코덱이 본문을 1024바이트 단위로 CBC(IV0) 리셋하며 decrypt 함

def aes_cbc_dec(data, key, iv=b'\x00'*16):
    """AES-128-CBC 복호 (No Padding). IV=0"""
    cipher = Cipher(algorithms.AES(key), modes.CBC(iv))
    decryptor = cipher.decryptor()
    return decryptor.update(data) + decryptor.finalize()

def aes_cbc_dec_chunked(data, key):
    """본문: 1024바이트 청크마다 CBC IV=0 리셋"""
    out = bytearray()
    for off in range(0, len(data), ENC_CHUNK):
        out += aes_cbc_dec(data[off:off+ENC_CHUNK], key)
    return bytes(out)

def strip_pkcs7(data):
    """마지막 블록의 PKCS#7 패딩 제거. 유효하지 않으면 원본 반환"""
    if not data:
        return data
    pad = data[-1]
    if 1 <= pad <= 16 and data[-pad:] == bytes([pad]) * pad:
        return data[:-pad]
    return data

def parse_tlv_fields(dec):
    """TLV 레코드(<size u32><id u32><len u32><value>, size=len+8)를 전수 선형 스캔해 (id -> [values]) 수집
    중첩/카운트-프리픽스 컨테이너까지 모두 포괄하도록 모든 오프셋에서 유효 프레이밍을 수집한다."""
    fields = {}
    n = len(dec)
    for i in range(0, n - 12):
        size, rid, ln = struct.unpack('<III', dec[i:i+12])
        if 0 <= ln <= n - (i + 12) and size == ln + 8 and 0 < rid < 0x10000:
            fields.setdefault(rid, []).append(dec[i+12:i+12+ln])
    return fields

def derive_docukey(fields, upper_key, wrap_id, label):
    """상위키 + 래핑값(wrap_id)으로 docukey 후보 생성. Marker 통과분만 반환"""
    kek = aes_cbc_dec(upper_key.encode(), HARDCODED_HEADER_KEY)[:16]
    out = []
    for w in fields.get(wrap_id, []):
        if len(w) >= 32:
            unwrap = aes_cbc_dec(w, kek)
            if unwrap[:16] == DOCUKEY_MARKER:
                out.append((label, unwrap[16:32]))
    return out

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('infile')
    ap.add_argument('outfile')
    a = ap.parse_args()

    try:
        with open(a.infile, 'rb') as infile:
            d = infile.read()
    except FileNotFoundError:
        sys.exit(f'입력 파일을 찾을 수 없습니다: {a.infile}')
    magic = d[:8]
    if magic == b'SCDSA002':
        # 헤더 크기 u32 @ [10:14], TLV는 14부터임
        tlv_off = 14
        header_size = struct.unpack('<I', d[10:14])[0]
    elif magic == b'SCDSA004':
        # 고정 92Byte 헤더: TLV 시작 오프셋 @ 0x38, TLV 크기 @ 0x3c
        tlv_off = struct.unpack('<I', d[0x38:0x3c])[0] or 92
        header_size = struct.unpack('<I', d[0x3c:0x40])[0]
    else:
        sys.exit(f'지원하지 않는 매직: {magic!r}')
    body_off = tlv_off + header_size
    body = d[body_off:]
    print(f'[*] magic={magic.decode()}, tlvOffset={tlv_off}, headerSize={header_size}, bodyOffset={body_off}, bodylen={len(body)}')

    # 1) 헤더 decrypt (하드코딩 키) — 002/004 공통
    hdr = aes_cbc_dec(d[tlv_off:tlv_off+header_size], HARDCODED_HEADER_KEY)
    f = parse_tlv_fields(hdr)
    hint_size = None
    if 0x1392 in f:
        try:
            hint_size = int(f[0x1392][0].rstrip(b'\x00'))
        except ValueError:
            pass
    print(f"[*] 헤더 복호 OK")

    # 2) docukey 후보 생성 (Marker로 상위키/경로 자동판별)
    candidates = []
    candidates += derive_docukey(f, MASTER_KEY, 0x13ee, 'master(0x13ee)')
    if not candidates:
        sys.exit('[-] docukey 유도 실패: Marker 미검증. Master key 또는 라이선스 확인 필요')

    # 3) 본문 decrypt → PKCS#7 패딩 제거(= 평문 실제 길이)
    label, dk = candidates[0]
    pt = strip_pkcs7(aes_cbc_dec_chunked(body, dk))
    # PKCS#7이 유효하지 않고 0x1392 힌트가 본문 이내면 보조 절단
    if hint_size and len(pt) == len(body) and 0 < hint_size <= len(body):
        pt = pt[:hint_size]

    try:
        with open(a.outfile, 'wb') as outfile:
            outfile.write(pt)
    except OSError as e:
        sys.exit(f'출력 파일을 쓸 수 없습니다: {a.outfile}: {e}')
    print(f'[+] docukey({label})={dk.hex()}')
    print(f'[+] 복호 성공 -> {a.outfile} ({len(pt)} bytes)')

if __name__ == '__main__':
    main()
```

위 파일을 ~/.local/bin/sds_decrypt.py 경로에 저장하고 실행 모드를 켠다.  
이제부터는 SDS 문서 보안이 걸린 파일을 간단히 아래와 같이 실행하여 문서 보안이 해제된 plaintext 파일을 얻을 수 있게 되었다. 🤫
```sh
$ sds_decrypt.py {SDS encrypted 입력 파일} {plaintext 출력 파일}
```

## 맺음말
원래 reverse engineering은 여러 분야에서 심층깊은 이해와 끝까지 파고드는 집요함과 집중력, 그러면서도 많은 시간이 필요하다. 그런데 AI에게 REA 툴을 쥐어주고 시켜보니, 단 몇 시간만에 내가 원하는 수준까지 reverse engineering에 성공하여 해킹이라고 할 수 있는 툴까지 제작할 수 있었다. 🚨  
그야말로 AI 때문에 대해킹의 시대가 열렸고, 늘 공격자가 기울어진 운동장의 유리한 위치에 서 있기 때문에, 방어자도 AI를 적극적으로 활용하여 방어해야 함을 다시 한 번 느꼈다.
