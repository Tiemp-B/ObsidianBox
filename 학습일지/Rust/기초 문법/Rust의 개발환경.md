---
Rust: " "
---
# 1. Rust 설치
Rust의 공식 설치 도구 **[[Rustup]]** 을 사용하여 설치한다.
## 1.1 Windows
관리자권한의 cmd나 PowerShell에서 아래 명령어를 실행한다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
## 1.2 macOS
mac에서도 터미널에 윈도우와 동일 명령어를 통해 설치가 가능하다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
또 다른 방법으로는 Homebrew(패키지 관리 애플리케이션)를 통해 설치가 가능하다.
Homebrew 설치
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
## 1.3 Linux
### 1.3.1 bash 명령
리눅스 역시 동일한 curl 명령어로 rustup을 설치할 수 있다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
### 1.3.2 패키지 관리자
```bash
### Debian
sudo apt install rustc cargo

### Fedora/RHEL/CentOS
sudo dnf install rust

### Arch Linux
sudo pacman -S rust

### SUSe
```

