---
cssclasses: cornell-note
tags:
  - rust
---

# Summary

Cargo.toml은 Cargo 프로젝트의 **매니페스트(manifest)** 파일로, 패키지 정보·의존성·빌드 설정을 [[Cargo]]가 읽을 수 있도록 **TOML** 형식으로 적는다.

---

<div class="cues-header">Cues</div>

# Notes

<aside>TOML 형식이란</aside>

TOML(Tom's Obvious, Minimal Language)은 사람이 읽기 쉬운 설정 파일용 포맷이다. 기본 구조는 `키 = 값`.

- 주석: `#`
- 자료형: 문자열 `"..."`, 정수 `42`, 실수 `3.14`, 불린 `true`/`false`, 날짜
- 배열: `["a", "b"]`
- 테이블(섹션): `[table]`, 중첩 `[a.b]`
- 인라인 테이블: `{ key = "v" }`
- 테이블 배열: `[[array]]`

<aside>기본 문법 예</aside>

```toml
# 주석
title   = "예시"        # 문자열
count   = 3             # 정수
ratio   = 1.5           # 실수
enabled = true          # 불린
tags    = ["a", "b"]    # 배열

[owner]                 # 테이블(섹션)
name = "홍길동"
```

<aside>Cargo.toml에 작성되는 내용 (주요 섹션)</aside>

- **`[package]`** — 패키지 메타데이터
    - `name`, `version`, `edition`(2015·2018·2021·2024), `authors`, `description`, `license`, `repository`
- **`[dependencies]`** — 의존 크레이트
    - `serde = "1.0"` (버전만)
    - `serde = { version = "1.0", features = ["derive"] }` (옵션 지정)
    - `mylib = { path = "../mylib" }` (로컬), `{ git = "...", branch = "..." }` (git)
- **`[dev-dependencies]`** — 테스트·예제용 (배포 바이너리엔 미포함)
- **`[build-dependencies]`** — `build.rs`(빌드 스크립트)용
- **`[features]`** — 선택적 기능 플래그
- **`[profile.dev]` / `[profile.release]`** — 빌드 최적화 (`opt-level`, `lto`, `debug` 등)
- **`[[bin]]` / `[lib]` / `[workspace]`** — 바이너리·라이브러리·워크스페이스 지정

<aside>의존성 버전 지정 (SemVer)</aside>

- `"1.2.3"` = `"^1.2.3"` : 1.2.3 이상 2.0.0 미만 (기본, 캐럿)
- `"~1.2.3"` : 1.2.3 이상 1.3.0 미만 (틸드)
- `"1.2.*"` : 와일드카드
- `">=1.2, <1.5"` : 범위
- `"*"` : 아무 버전 (비권장)

<aside>전체 예시</aside>

```toml
[package]
name = "my_project"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
rand = "0.8"

[dev-dependencies]
criterion = "0.5"

[profile.release]
opt-level = 3
lto = true
```

<aside>Cargo.toml vs Cargo.lock</aside>

- **Cargo.toml**: 사람이 직접 적는 **요구 버전 범위** (예: `"1.0"`)
- **Cargo.lock**: Cargo가 자동 생성하는 **확정 버전** (예: `1.0.197`) → 재현 가능한 빌드 보장
- 라이브러리는 보통 Cargo.lock을 커밋하지 않고, 실행 바이너리 프로젝트는 커밋한다.

---

<aside>관련 노트</aside>

- [[Cargo]] — Cargo.toml을 읽어 동작하는 패키지 관리자
- 사용 맥락: [[1. Rust의 개발 환경]]
