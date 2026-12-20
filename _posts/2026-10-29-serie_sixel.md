---
title: "터미널에서 Git 커밋 graph 이쁘게 보기"
category: [Tools]
toc: true
toc_label: "이 페이지 목차"
---

Windows Terminal 환경에서 Git 커밋 그래프를 이쁘게 보기 (직접 패치)

## 터미널 환경에서 ASCII Git 커밋 그래프
일반적으로 터미널 환경에서 Git 커밋 그래프는 아래와 같이 실행하면 ASCII 그래프로 출력된다.
```sh
$ git log --graph --all --oneline
```

편의상 아래와 같이 Git 전역 config에 alias로 추가한 후에, "git graphascii" 명령을 실행할 수도 있다.
```sh
$ git config --global alias.graphascii 'log --graph --all --oneline'
```
결과로 ~/.gitconfig 파일에 아래와 같이 추가된다.
```ini
[alias]
    graphascii = log --graph --all --oneline
```
<br>

그런데 아무래도 ASCII로 출력되다 보니, 복잡한 그래프에서는 직관적으로 눈에 들어오지는 않는 문제점이 있다.  
물론 Web 환경이나 VS Code 등에서는 그래픽으로 표현되어 알아보기 좋게 표시되지만, 사용 중인 터미널에서 바로 Git 그래프를 보는 것이 편할 때가 있으므로 ([LazyGit](https://github.com/jesseduffield/lazygit)이 꽤 괜찮게 출력되긴 함), 이 경우를 위한 방법을 소개한다.

## Windows Terminal 그래픽 프로토콜
내가 주력으로 사용하는 [Windows Terminal](https://github.com/microsoft/terminal)은 1.22 버전부터 Sixel 그래픽 프로토콜을 지원한다.  
예를 들어 Windows Terminal에서 아래와 같이 Sixel 그래픽을 테스트 할 수 있다.
```sh
$ printf '\ePq"1;1;60;20#0;2;100;0;0#0!60~-!60~-!60~\e\\\n'
```
결과로 아래와 같이 60x20 크기의 빨간색 사각형이 출력된다.  
![](/assets/images/red_rectangle.png)
<br>

이번에는 원을 출력해보자. 아래와 같이 파이썬 코드를 작성한다. (원의 방정식 $\mathrm{(x-a)^2 + (y-b)^2 = r^2}$ 이용)
```python
#!/usr/bin/env python3
import sys
W, H = 60, 66
cx = cy = 29.5
r = 29
R = 100
G = 100
B = 0
s = f'\x1bPq"1;1;{W};{H}#0;2;{R};{G};{B}#0'
for band in range(11):
    if band:
        s += '-'
    for x in range(W):
        mask = 0
        for bit in range(6):
            y = band * 6 + bit
            if y < 60 and (x-cx)**2 + (y-cy)**2 <= r**2:
                mask |= 1 << bit
        s += chr(63 + mask)
s += '\x1b\\'
sys.stdout.write(s)
sys.stdout.flush()
```
이 파이썬 코드를 실행시키면 아래와 같이 60x60 크기의 노란색 원이 출력된다.  
![](/assets/images/yellow_circle.png)  
<br>

추가로 아래와 같이 [libsixel](https://github.com/saitoha/libsixel) 툴을 설치하면 터미널에서 바로 PNG/JPG 파일 등의 이미지를 볼 수 있다.
```sh
$ sudo apt install libsixel-bin
$ img2sixel {PNG/JPG 파일}
```

> ℹ️ 참고로 나는 터미널 환경에서는 파일 탐색기로 주로 [Yazi](https://github.com/sxyazi/yazi)를 사용하는데, 이 툴은 각종 언어의 파일 미리보기는 물론이고 (신택스 하이라이팅 지원), 자체적으로 Kitty/Sixel 그래픽 프로토콜을 사용하여 PNG/JPG과 같은 그래픽 파일의 미리보기도 지원하므로 아주 편리하다.

## 터미널 환경에서 그래픽 Git 커밋 그래프
찾아보니 터미널 Git 커밋 그래프를 그래픽으로 출력해 주는 오픈소스에 [Serie](https://github.com/lusingander/serie) 툴이 있었다. 이 툴은 현재 터미널 그래픽 프로토콜로 iTerm2, Kitty를 지원하고 있어서, iTerm2, WezTerm, Hyper, Tabby 등의 터미널에서는 Git 커밋 그래프가 올바르게 표시된다.  
그런데 내가 주력으로 사용하는 Windows Terminal은 Sixel 그래픽 프로토콜만 지원하는 반면에, 현재 Serie는 Sixel 그래픽 프로토콜은 지원하지 않고 있어서, 결국 Serie 툴은 Windows Terminal에서는 정상적으로 그래프가 출력되지 않는 문제점이 있었다. 😓  
<br>

대안으로 내가 직접 Serie 저장소를 fork하여 Claude Code의 도움을 받아서 Serie가 Sixel 그래픽 프로토콜도 지원하도록 구현하였고, 내 GitHub 계정에도 올려 놓았다. ([내 serie 저장소](https://github.com/yrpark99/serie))  
필요한 경우, 아래와 같이 clone 받아서 빌드할 수 있다.
```sh
$ git clone https://github.com/yrpark99/serie.git
$ cd serie/
$ cargo build --release
```
또는 아래와 같이 MUSL 라이브러리를 이용하여 staick link로 빌드할 수도 있다.
```sh
$ rustup target add x86_64-unknown-linux-musl
$ cargo build --release --target=x86_64-unknown-linux-musl
```
또는 [Releases](https://github.com/yrpark99/serie/releases) 페이지에 x86_64 Linux 용 실행 파일을 올려 놓았으므로, 아래와 같이 prebuilt 된 버전을 받아서 설치할 수 있다.
```sh
$ LATEST_VERSION=$(curl -s "https://api.github.com/repos/yrpark99/serie/releases/latest" | grep -Po '"tag_name": "v\K[^"]*')
$ wget https://github.com/yrpark99/serie/releases/latest/download/serie-${LATEST_VERSION}-x86_64-unknown-linux-musl.tar.gz
$ tar xfz serie-${LATEST_VERSION}-x86_64-unknown-linux-musl.tar.gz
$ sudo install --strip serie /usr/local/bin/
```
<br>

설치가 끝났으면 Git 저장소 경로에서 아래와 같이 실행시키면, 이제 Windows Terminal에서도 정상적으로 그래프가 표시된다.
```sh
$ serie
```

마찬가지로 편의상 아래와 같이 Git 전역 config에 alias로 추가할 수 있다. (아래에서 `!`는 Git 내부 명령이 아니라 외부 Shell 명령임을 나타냄)
```sh
$ git config --global alias.graph '!serie'
```
결과로 ~/.gitconfig 파일에 아래와 같이 추가된다.
```ini
[alias]
    graph = !serie
```
이후부터는 아래와 같이 실행시킬 수 있다.
```sh
$ git graph
```

참고로 Serie에서 `?` 키를 누르면 도움말이 출력된다.

## 맺음말
Serie 툴은 Rust로 구현되어 있고 나는 Sixel 그래픽 프로토콜도 잘 모르므로, Serie 툴에 Sixel 그래픽 프로토콜도 지원하려면 쉽지 않았을 텐데, Claude Code 덕분에 별 어려움없이 구현할 수 있었다.
