---
title: "My PGP Decrypt 구현"
category: [Tools]
toc: true
toc_label: "이 페이지 목차"
---

Windows 환경에서 내가 편하게 사용하려고 PGP decrypt 툴을 만들어 보았다.

## 동기
Windows 환경에서 PGP 파일을 encrypt/decrypt 할 때, 보통 [gpg4win](https://www.gpg4win.org/) 툴을 사용해서 작업하게 된다. 물론 이 툴은 훌륭하지만, decrypt 시에 본인의 PGP 암호를 입력해야 한다는 번거로움과, 속도가 조금 느리다는 단점이 있고, 한 번 실행하면 계속 실행 프로세스가 떠 있게 된다.  
나는 업무상 가끔 PGP 파일을 encrypt/decrypt 할 일이 있어서, PGP decrypt 시에 암호 입력없이 (즉, 자동으로 미리 설정된 암호를 가지고 와서) 수행하면서 decrypt 속도가 빠른 툴을 찾아 보았으나 찾지 못하였고, AI를 사용하여 직접 만들어 보기로 하였다.

## 구현
Claude Code를 사용하여 Rust 언어로 내 입맛에 맞게 PGP decrypt 툴을 구현하였다.  
Windows GUI 프레임워크로는 [Native Windows GUI](https://github.com/gabdube/native-windows-gui)를 사용하였고, PGP 라이브러리는 [rPGP](https://github.com/rpgp/rpgp)를 사용하였다. 참고로 Windows 콘솔 환경에서도 decrypt 할 수 있도록 구현하였다.  
구현한 전체 소스는 [MyPgpDecrypt](https://github.com/yrpark99/MyPgpDecrypt) 저장소에 올려 놓았다.

## 직접 빌드
아래와 같이 소스를 clone 받은 후에 디렉토리로 이동한다.
```sh
git clone https://github.com/yrpark99/MyPgpDecrypt.git
cd MyPgpDecrypt/
```
이 프로그램은 Windows 전용이므로, 편의상 `.cargo/config.toml` 파일을 아래와 같이 작성하였다.
```toml
[build]
target = "x86_64-pc-windows-gnu"
```
따라서 Linux 환경에서는 먼저 아래와 같이 Windows 크로스 툴체인을 설치한다.
```sh
sudo apt install binutils-mingw-w64-x86-64 gcc-mingw-w64-x86-64
rustup target add x86_64-pc-windows-gnu
```
이후 아래와 같이 실행시키면 Windows 용으로 빌드된다.
```sh
cargo build --release
```
결과로 target/x86_64-pc-windows-gnu/release/MyPgpDecrypt.exe 파일이 생성된다.

## 실행 파일만 다운로드
[MyPgpDecrypt Releases](https://github.com/yrpark99/MyPgpDecrypt/releases) 페이지에서 prebuilt 된 실행 파일만 다운로드 받을 수 있다.  
또는 아래와 같이 curl로 받을 수 있다.
```sh
curl -L -o MyPgpDecrypt.exe https://github.com/yrpark99/MyPgpDecrypt/releases/latest/download/MyPgpDecrypt.exe
```
또는 아래와 같이 wget으로 받을 수도 있다.
```sh
wget -q https://github.com/yrpark99/MyPgpDecrypt/releases/latest/download/MyPgpDecrypt.exe
```

## 사용법
사용법은 위 저장소의 README.md에 간단히 적어 놓았다.  
간단히 언급하면 "설정" 창에서 본인 PGP private key와 암호를 입력하여 저장한다. 결과로 `%APPDATA%\MyPgpDecrypt\` 폴더에 설정 파일이 저장된다.  
설정 파일 중에서 `%APPDATA%\MyPgpDecrypt\key.bin` 파일은 입력된 PGP private key와 암호를 Windows DPAPI로 암호화하여 저장하여 유출 위험을 줄였다. 만약에 이 파일을 지우면 저장된 개인키/암호가 사라지므로, 다시 "설정" 창에서 입력해야 한다.  
또, `%APPDATA%\MyPgpDecrypt\window.ini` 파일은 실행 프로그램의 메인 창의 위치 등을 저장한다. 만약에 이 파일을 지우면 디폴트 위치로 시작된다.  
<br>

추가로 탐색기 우클릭 메뉴를 등록하면 레지스트리 `HKCU\Software\Classes\SystemFileAssociations\.pgp\shell\MyPgpDecrypt` 항목으로 설정되어, 이후에는 탐색기 등에서 PGP 파일들을 선택한 후에 마우스 우클릭하면 <span style="color:blue">**"내 PGP key로 복호화"**</span> 항목이 보이고, 이것을 선택하면 선택된 파일들이 바로 PGP decrypt가 된다. (주로 내가 사용하는 방식)  
<br>

## 맺음말
실제로 몇 번 사용해 보니, 내가 원했던 대로 편리하고 빠르게 PGP 파일들을 decrypt 할 수 있어서 나름 유용하여, 블로그에도 정리해 보았다. 🙂
