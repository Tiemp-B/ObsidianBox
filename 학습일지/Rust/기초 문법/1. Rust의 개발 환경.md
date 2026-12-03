---
Rust: " "
---
# 1. Rust 설치
Rust의 공식 설치 도구 **[[Rustup]]** 을 사용하여 설치한다.

# 2. Rustup
Rustup은 각종 도구, 컴파일러, rust 버전 등을 설치 및 업데이트, 관리하는 역할을 한다.
- toolchain : 버전, 채널을 자유로이 설치 및 전환
    - stable
    - beta
    - nightly
    - 특정 버전
- 컴포넌트 : 툴체인에 포함되는 도구
    - rustc : Rust 컴파일러
    - Cargo : 패키지 관리자
    - rust-std : Rust 표준 라이브러
    - rust-docs : 오프라인 문서
    - rustfmt : 코드 자동 정렬
    - clippy : rust용 린터
    - rust-analyzer : IDE 언어 서버
    - rust-src : 표준 라이브러리 소스 (IDE 분석, 표준 라이브러리 재빌드용)
    - llvm-tools : objdump(바이너리 파일의 내부 정보를 분석하고 역어셈블하는 리눅스/유닉 계열의 명령어 도구) 같은 LLVM(모듈식으로 재사용 가능한 컴파일러와 툴체인 기술의 집합체) 바이너리 도구
    - miri : 정의되지 않은 동작 검사기 (nightly 전용)
- 타깃 : 크로스 컴파일용 표준 라이브러리
- 프로필 (처음 설치할 컴포넌트 묶음)
- 폴더별 툴체인 지정
- rustup 자체
# 3. Cargo
[[Cargo]]는 Rust의 패키지 관리자이자 빌드시스템이다. 
Rust 프로젝트의 생성, 관리, 빌드, 배포 등을 보조한다.
