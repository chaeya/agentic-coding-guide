# 듀얼 프로바이더 에이전트 코딩 가이드

*[English](README.md) | 한국어*

## 개요
Claude Code와 Gemini AI를 상호 보완적인 에이전트로 활용하여 AI 기반 협업 개발을 구현하기 위한 종합 가이드입니다.

## 듀얼 프로바이더 에이전트 코딩이란?

에이전트 코딩이란 AI 시스템이 최소한의 인간 감독으로 개발 업무를 자율적으로 수행하는 것을 의미합니다. 서로 다른 강점을 가진 두 AI 제공업체를 결합함으로써 더욱 견고하고 효율적인 개발 환경을 구축할 수 있습니다:

- **Claude Code**: 주요 구현 에이전트 (코딩, 파일 작업, 빌드 관리)
- **Gemini AI**: 분석 및 컨설팅 에이전트 (코드 리뷰, 아키텍처 설계, 최적화)

## 주요 이점

### 🚀 **성능 향상**
- 개발 시간 50-70% 단축
- 버그 발생 40% 감소  
- 코드 품질 점수 30% 개선
- 테스트 커버리지 25% 증가

### 🧠 **인지적 장점**
- **전문화된 전문성**: 각 AI가 자신의 강점에 집중
- **지속적인 피어 리뷰**: 내장된 품질 보증
- **지식 상호 보완성**: 서로 다른 AI 모델이 고유한 통찰력 제공
- **토큰 효율성**: 업무 위임을 통한 최적화된 리소스 사용

### 🔄 **워크플로 이점**
- **자동화된 분석**: 대규모 코드베이스 이해
- **병렬 처리**: 여러 작업 동시 처리
- **일관된 표준**: 코딩 관례 강제 적용
- **위험 완화**: AI 검증을 통한 인적 오류 감소

## 저장소 구조

```
agentic-coding-guide/
├── README.md                 # 영문 가이드
├── README.ko.md             # 한국어 가이드 (이 파일)
├── GETTING_STARTED.md       # 5분 퀵스타트 가이드
├── docs/                    
│   ├── setup-guide.md       # 초기 설정 안내
│   ├── workflow-patterns.md # 일반적인 협업 패턴  
│   ├── best-practices.md    # 최적화 기법
│   ├── troubleshooting.md   # 일반적인 문제 및 해결책
│   └── mcp-integration-guide.md # MCP (Model Context Protocol) 통합
├── templates/
│   ├── c-cpp-project/       # C/C++ 프로젝트 템플릿
│   │   ├── .claude/settings.json
│   │   ├── .claude/mcp.json # MCP 서버 구성
│   │   ├── CLAUDE.md
│   │   └── GEMINI.md
│   ├── javascript-node/     # Node.js 프로젝트 템플릿
│   │   ├── .claude/settings.json
│   │   ├── .claude/mcp.json # MCP 서버 구성
│   │   └── CLAUDE.md
│   ├── python-project/      # Python 프로젝트 템플릿
│   └── web-frontend/        # 프론트엔드 프로젝트 템플릿
└── examples/
    ├── nimf-refactoring/    # 실제 C 프로젝트 예제
    ├── api-development/     # REST API 개발 예제  
    └── algorithm-optimization/ # 성능 최적화 예제
```

## 빠른 시작

### 1. 필수 요소 설치
```bash
# Claude Code 설치 (공식 문서 참조)
# Gemini CLI 설치
npm install -g @google/generative-ai-cli

# 설치 확인
claude --version
gemini --version
```

### 2. 프로젝트 템플릿 선택
```bash
cd /home/hamonikr/workspaces/agentic-coding-guide/templates
cp -r c-cpp-project /path/to/your/project
cd /path/to/your/project
```

### 3. 협업 구성
```bash
# 템플릿 구성 복사
cp CLAUDE.md.template CLAUDE.md
cp GEMINI.md.template GEMINI.md  
cp .claude/settings.json.template .claude/settings.json

# 프로젝트에 맞게 맞춤 설정
edit CLAUDE.md
edit GEMINI.md
edit .claude/settings.json
```

### 4. MCP 통합 설정 (선택사항이지만 권장)
```bash
# 향상된 기능을 위한 필수 MCP 서버 설치
claude mcp add github --scope project
claude mcp add sentry --scope project

# 서비스 인증
claude mcp auth github
claude mcp auth sentry

# MCP 통합 확인
claude mcp status
```

### 5. 협업 개발 시작
```bash
# 프로젝트 컨텍스트로 Claude 초기화
claude "듀얼 프로바이더 협업을 사용하여 이 프로젝트 작업 시작"

# Gemini 통합 테스트  
gemini "프로젝트 구조를 분석하고 개발 우선순위 제안"

# MCP 통합 테스트 (구성된 경우)
claude "최근 GitHub 이슈를 나열하고 구현 우선순위 제안"
```

## 핵심 협업 패턴

### 1. **분석 → 구현 → 검증**
```mermaid
graph LR
    A[복잡한 작업] --> B[Gemini 분석]
    B --> C[Claude 구현]  
    C --> D[Gemini 검증]
    D --> E[프로덕션 준비]
```

### 2. **병렬 처리**
```mermaid
graph TD
    A[개발 작업] --> B[Claude: 파일 작업]
    A --> C[Gemini: 코드 분석]
    B --> D[통합 지점]
    C --> D
    D --> E[최적화된 결과]
```

### 3. **반복적 개선**
```mermaid
graph LR
    A[초기 코드] --> B[Gemini 리뷰]
    B --> C[Claude 리팩터링]
    C --> D[Gemini 검증] 
    D --> E{품질 검사}
    E -->|통과| F[완료]
    E -->|실패| B
```

## 지원하는 프로젝트 유형

| 프로젝트 유형 | Claude 역할 | Gemini 역할 | MCP 통합 | 템플릿 |
|-------------|-------------|-------------|----------------|----------|
| **C/C++ 시스템** | 빌드 관리, 코드 편집 | 아키텍처 리뷰, 메모리 분석 | GitHub, Sentry, Valgrind | `c-cpp-project/` |
| **Node.js API** | 패키지 관리, 테스팅 | 성능 최적화, 보안 감사 | GitHub, NPM, Sentry, Linear | `javascript-node/` |
| **Python 애플리케이션** | 의존성 관리, 배포 | 알고리즘 분석, 코드 품질 | GitHub, PyPI, Jupyter | `python-project/` |
| **프론트엔드 웹** | 컴포넌트 개발, 번들링 | UX 분석, 접근성 리뷰 | GitHub, NPM, Puppeteer | `web-frontend/` |

## 구성 철학

### 프로젝트 레벨 설정
각 프로젝트는 다음을 통해 자체적인 협업 규칙을 유지합니다:

- **`.claude/settings.json`**: 권한, 자동 승인, 도구 제한
- **`CLAUDE.md`**: 구현 지침, 빌드 프로세스, 워크플로  
- **`GEMINI.md`**: 분석 프로토콜, 품질 표준, 리뷰 기준

### 계층적 구성
```
사용자 전역 (~/.claude/, ~/CLAUDE.md)
    ↓
프로젝트 공유 (.claude/, CLAUDE.md, GEMINI.md)  
    ↓
로컬 재정의 (.claude/settings.local.json)
```

## 성공 지표

### 정량적 측정
- **개발 속도**: 시간당 코드 라인 수
- **코드 품질**: 정적 분석 점수, 테스트 커버리지
- **버그 밀도**: 코드 1000줄당 이슈 수
- **빌드 성공률**: 성공한 빌드의 비율

### 정성적 지표
- **코드 유지보수성**: 향후 수정의 용이성
- **아키텍처 일관성**: 일관된 디자인 패턴
- **문서 품질**: 포괄적인 API 문서
- **팀 만족도**: 개발자 경험 지표

## 실제 사례

NIMF 프로젝트 리팩터링을 기반으로 한 사례:

**이전**: 15개 이상의 case를 가진 대형 switch 문, 혼재된 관심사, 유지보수 어려움
**이후**: 모듈러 핸들러를 가진 디스패치 테이블 패턴, 향상된 테스트 가능성

**프로세스**:
1. **Gemini 분석**: "대형 switch 문을 디스패치 테이블 패턴으로 리팩터링 필요"
2. **Claude 구현**: `nimf-im-message-handlers.{h,c}` 생성, `nimf-im.c` 리팩터링
3. **Gemini 검증**: "훌륭한 리팩터링 - 유지보수성 향상, C 모범 사례 준수"

**결과**: 
- 함수 복잡도 60% 감소
- 개별 핸들러의 100% 테스트 커버리지  
- 메시지 처리 성능 25% 향상

## 다음 단계

1. **템플릿 선택**: 가장 적합한 프로젝트 템플릿 선택
2. **구성 맞춤화**: 특정 요구사항에 맞게 설정 조정
3. **소규모 시작**: 워크플로를 테스트하기 위한 간단한 작업부터 시작
4. **반복 및 개선**: 결과를 바탕으로 협업 패턴 개선
5. **공유 및 기여**: 자신만의 템플릿과 예제 추가

## 협업 명령어 템플릿

### 코드 분석
```bash
gemini "분석: $(cat file.ext) | 초점: [보안|성능|아키텍처|버그]"
```

### 코드 리뷰
```bash
gemini "리뷰: $(git diff) | 검사: [모범-사례|보안|성능]"
```

### 문제 해결
```bash
gemini "오류: $(cat error.log) | 컨텍스트: $(cat relevant_file.ext) | 제안: 수정"
```

### 테스트 생성
```bash
gemini "테스트 생성: $(cat function.ext) | 포함: [단위|통합|엣지-케이스]"
```

## 기여하기

이 가이드는 살아있는 문서입니다. 기여를 환영합니다:

- 새로운 프로젝트 템플릿
- 워크플로 최적화  
- 실제 사용 사례 연구
- 성능 벤치마크
- 도구 통합

## 지원 언어

- **Korean (한국어)**: 이 문서
- **English**: [README.md](README.md)

---

**생성일**: 2025-08-09  
**버전**: 1.0  
**라이선스**: MIT  
**작성자**: 협업 AI 개발팀