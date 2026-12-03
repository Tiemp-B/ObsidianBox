---
cssclasses: cornell-note
tags:
  - rust
---

# Summary

Cargo는 Rust의 공식 패키지 관리자이자 빌드 시스템이다. 프로젝트 생성·의존성 관리·빌드·테스트·실행·문서화·배포를 하나의 도구로 처리한다.

---

<div class="cues-header">Cues</div>

# Notes

<aside>역할</aside>

- **패키지 관리자**: 외부 패키지(크레이트)를 [crates.io](https://crates.io)에서 받아 의존성으로 관리
- **빌드 시스템**: 소스 컴파일·링크·산출물 생성을 표준화된 명령으로 수행
- [[Rustup]] 툴체인의 컴포넌트로 함께 설치됨

<aside>주요 명령어</aside>

```sh
cargo new 프로젝트명     # 새 프로젝트 생성 (cargo init : 현재 폴더에 생성)
cargo build            # 빌드 (--release : 최적화 빌드)
cargo run              # 빌드 + 실행
cargo check            # 컴파일 검사만 (바이너리 생성 X, 빠름)
cargo test             # 테스트 실행
cargo add 크레이트명     # 의존성 추가 (Cargo.toml에 기록)
cargo update           # 의존성 버전 업데이트
cargo doc --open       # 문서 생성 후 열기
cargo fmt              # 코드 자동 정렬 (rustfmt)
cargo clippy           # 린트 검사 (clippy)
cargo publish          # crates.io에 배포
```

<aside>핵심 파일·폴더</aside>

- **[[Cargo.toml]]**: 패키지 메타데이터·의존성을 적는 매니페스트(설정 파일)
- **Cargo.lock**: 의존성의 실제 버전을 고정 → 재현 가능한 빌드 보장
- **src/**: 소스 코드(main.rs·lib.rs), **target/**: 빌드 산출물

<aside>크레이트(Crate)</aside>

- Rust의 컴파일·배포 단위이자 패키지. 바이너리 크레이트(실행 파일)와 라이브러리 크레이트로 나뉨
- 공식 레지스트리 **crates.io**에서 의존성을 내려받음

---

<aside>관련 노트</aside>

- [[Rustup]] — Cargo를 설치·관리하는 툴체인 관리자
- [[Cargo.toml]] — Cargo의 매니페스트 파일
- 사용 맥락: [[1. Rust의 개발 환경]]
