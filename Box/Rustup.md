---
Rust: " "
cssclasses: cornell-note
tags:
---

# Summary

Rustup은 Rust의 공식 설치도구이며 설치 및 업데이트를 관리하는 툴체인이다. 여러 버전의 Rust를 동시에 관리할 수 있게 한다

---

<div class="cues-header">Cues</div>

# Notes

<aside>설치 방법</aside>

## 1 Windows
관리자권한의 cmd나 PowerShell에서 아래 명령어를 실행한다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
## 2 macOS
mac에서도 터미널에 윈도우와 동일 명령어를 통해 설치가 가능하다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
또 다른 방법으로는 Homebrew(패키지 관리 애플리케이션)를 통해 설치가 가능하다.
Homebrew 설치
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
## 3 Linux
### 3.1 bash 명령
리눅스 역시 동일한 curl 명령어로 rustup을 설치할 수 있다.
```
curl --proto '=https' ==tlsv1.2 -sSf https://sh.rustup.rs | sh
```
### 3.2 리눅스 배포판
리눅스 배포판에서
```bash
### Debian
sudo apt install rustc cargo

### Fedora/RHEL/CentOS
sudo dnf install rust

### Arch Linux
sudo pacman -S rust

### SUSE
sudo zypper install rust cargo
```



---

<aside>버전 관리</aside>

```sh
# 기본 버전 변경
rustup default beta

# 특정 프로젝트에 버전 지정
cd 프로젝트경로
rustup override set 버전명

# stable, beta, nighly 버전 업데이트
rustup update

# 지정 도구 설치
rustup component add 도구명

# 
```

---

<aside>문단 3 제목</aside>

문단 3

