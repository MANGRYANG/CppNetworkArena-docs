# CppNetworkArena 개발 문서

> C++ 및 Boost.Asio 기반 실시간 네트워크 아레나 게임인 CppNetworkArena의 개발 과정, 구조 설계, 구현 기록 및 테스트 결과를 정리한 문서 저장소입니다.

이 저장소는 CppNetworkArena 본 프로젝트의 코드 저장소가 아니라, 개발 과정에서 작성한 설계 문서와 구현 기록을 관리하기 위한 문서 레포지토리입니다.

### CppNetworkArena 코드 저장소
[![CppNetworkArena](https://img.shields.io/badge/CppNetworkArena-Repository-blue?style=for-the-badge&logo=cplusplus)](https://github.com/MANGRYANG/CppNetworkArena)

### 문서 저장소
[![CppNetworkArena Docs](https://img.shields.io/badge/CppNetworkArena-Documentation-purple?style=for-the-badge&logo=obsidian)](https://github.com/MANGRYANG/CppNetworkArena-docs)

---

## 프로젝트 개요

CppNetworkArena는 C++과 Boost.Asio를 기반으로 구현한 실시간 클라이언트-서버 네트워크 아레나 게임 프로젝트입니다.

클라이언트는 플레이어 입력을 서버에 전달하고, 서버가 이동, 충돌, 득점 및 게임 상태를 결정하는 서버 권위형(Server-Authoritative) 구조를 사용합니다.

서버에서 생성한 WorldStateSnapshot 메시지를 클라이언트에 전달하여 게임 상태를 동기화하며, 클라이언트에서는 Snapshot History와 보간을 이용하여 자연스러운 플레이어 움직임을 렌더링합니다.

또한 DirectX 11 기반의 3D 게임 월드 렌더링, Direct2D / DirectWrite 기반의 게임 HUD, Dear ImGui 기반의 Network Monitor를 구현하여 게임 플레이와 네트워크 상태를 함께 확인할 수 있도록 구성하였습니다.

---

## 문서화 목표

이 문서 저장소는 단순한 개발 일지가 아니라, CppNetworkArena를 구현하면서 어떤 구조를 설계하였고, 어떤 문제가 발생했으며, 이를 어떤 방식으로 해결했는지 기록하기 위한 공간입니다.

---

## 저장소 구조

```text
CppNetworkArena/
├── Canvas/
│   └── Obsidian Canvas 관련 파일
│
├── Images/
│   └── 개발 과정 및 실험 결과 스크린샷
│
├── CppNetworkArena/
│   ├── 01. 프로젝트 기반 환경 구축
│   │   ├── 001. 초기 CMake 프로젝트 구성.md
│   │   └── 002. vcpkg 기반 Boost.Asio 라이브러리 연동.md
│   ├── ...
│   └── 14. Dear ImGui 기반 네트워크 모니터링
│       ├── 082. Dear ImGui 기반 UI 윈도우 렌더링.md
│       ├── 083. 네트워크 모니터링용 UI 윈도우 구성.md
│       └── ...
│
└── Template/
    ├── Docs_Template.md
    └── Review_Template.md
```
