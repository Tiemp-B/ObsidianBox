---
cssclasses: cornell-note
tags:
  - rust
---

# Summary

Rustup은 Rust의 공식 설치 도구이자 툴체인 관리자이다. 여러 버전(채널)의 Rust와 관련 도구(컴포넌트)를 설치·업데이트·전환하도록 관리한다.

---

<div class="cues-header">Cues</div>

# Notes

<aside>설치 방법</aside>

## 1 Windows
공식 사이트 [rustup.rs](https://rustup.rs)에서 **rustup-init.exe** 를 내려받아 실행하거나, 패키지 관리자로 설치한다.
```
winget install Rustlang.Rustup
```
> Windows의 cmd/PowerShell은 `| sh` 파이프를 쓰지 않으므로, 아래 Unix용 curl 명령 대신 위 방법을 쓴다. (C/C++ 링커로 Visual Studio Build Tools가 필요할 수 있다.)

## 2 macOS
터미널에서 아래 명령어로 설치한다.
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
또는 Homebrew(패키지 관리 애플리케이션)로 설치할 수 있다.
```
# Homebrew 설치
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
# rustup 설치
brew install rustup
```

## 3 Linux
### 3.1 bash 명령
동일한 curl 명령어로 rustup을 설치할 수 있다.
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
### 3.2 리눅스 배포판 패키지
배포판 저장소로도 설치할 수 있으나, 버전이 낮거나 rustup 없이 rustc·cargo만 깔릴 수 있다.
```bash
### Debian/Ubuntu
sudo apt install rustc cargo

### Fedora/RHEL/CentOS
sudo dnf install rust cargo

### Arch Linux
sudo pacman -S rustup

### SUSE
sudo zypper install rust cargo
```

---

<aside>명령어</aside>

```sh
# 설치 확인 / 상태
rustup --version
rustup show

# 기본 채널(버전) 변경
rustup default stable        # stable | beta | nightly | 특정버전

# 특정 프로젝트에만 버전 지정 (해당 폴더에 적용)
cd 프로젝트경로
rustup override set 버전명

# 툴체인·컴포넌트 업데이트
rustup update

# 지정 도구(컴포넌트) 설치
rustup component add 도구명   # 예: clippy, rustfmt, rust-analyzer

# 크로스 컴파일 타깃 추가
rustup target add 타깃명

# rustup 자체 제거
rustup self uninstall
```

---

<aside>Rustup이 관리하는 것</aside>

- **toolchain(툴체인)**: 채널(stable·beta·nightly)·버전 단위의 Rust 묶음 — 자유롭게 설치·전환
- **component(컴포넌트)**: 툴체인에 포함되는 도구 — rustc(컴파일러), [[Cargo]](패키지 관리자), rust-std, rustfmt, clippy, rust-analyzer 등
- **target(타깃)**: 크로스 컴파일용 표준 라이브러리
- **profile(프로필)**: 처음 설치할 컴포넌트 묶음 (minimal·default·complete)
- 폴더별 툴체인 지정(override), rustup 자체 업데이트까지 관리

---

<aside>관련 노트</aside>

- [[Cargo]] — rustup 툴체인의 컴포넌트로 함께 설치되는 패키지 관리자
- 사용 맥락: [[1. Rust의 개발 환경]]
