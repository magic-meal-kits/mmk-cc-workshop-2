# mmk-cc-workshop-2

Claude Code 워크샵 실습을 위한 스타터 프로젝트입니다.

이 프로젝트를 fork하여 Claude Code 웹에서 바로 자동화 바이브 코딩을 시작할 수 있습니다.

## 시작하기

### 1. Fork

이 저장소를 본인 GitHub 계정으로 Fork합니다.

### 2. Claude Code 웹에서 열기

[claude.ai/code](https://claude.ai/code) 에서 Fork한 저장소를 연결합니다.

### 3. 코딩 시작

세션이 시작되면 자동으로 환경 체크리스트가 실행됩니다:

```
=== Environment Checklist ===
Hostname : vm
User     : root
OS       : Linux ...
CPU      : 4 cores
Memory   : 15Gi
Disk     : 31G free
Git      : git version ...
Python   : Python 3.x.x
Node     : v2x.x.x
mmk      : installed
=== Ready! ===
```

## mmk CLI

mmk (Magic Meal Kits)는 YouTube 자막 추출, 메타데이터 조회 등을 지원하는 CLI 도구입니다.

> **참고:** 현재 토큰은 YouTube 전용입니다. `mmk youtube` 명령어만 사용하세요.
> `mmk notion`, `mmk paymint` 등 다른 명령어는 권한이 없어 실패합니다.

### 사용 가능한 명령어

```bash
# YouTube 자막 추출
mmk youtube transcript <youtube-url>
mmk youtube transcript <youtube-url> --format json
mmk youtube transcript <youtube-url> --format srt

# YouTube 메타데이터 조회
mmk youtube metadata <youtube-url>

# YouTube 영상 타입 확인 (일반 영상 vs Short)
mmk youtube videotype <youtube-url>
```

## 사전 준비

- GitHub 계정
- Claude Code 접근 권한 (Pro/Team/Enterprise)
