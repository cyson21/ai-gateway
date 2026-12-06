# AI Gateway

[![CI](https://github.com/cyson21/ai-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/cyson21/ai-gateway/actions/workflows/ci.yml)

여러 서비스가 대규모 언어 모델(LLM)을 호출할 때 인증과 사용량 제한을 한곳에서 관리할 수 있도록 Spring WebFlux로 게이트웨이를 만들었습니다. 조직마다 호출 한도를 따로 두고, 이미 받아 둔 답변도 같은 조직의 요청에만 재사용합니다.

기본 설정은 실제 모델 API에 연결하지 않고, 테스트용 모델 두 개로 호출 실패 시 다른 모델을 시도하는 과정을 확인합니다. 첫 모델 호출에 실패하면 다음 후보가 있는 경우에만 시도하고, 정해진 한도에 도달하면 멈춥니다.

[백엔드 테스트와 관리 화면 빌드](#실행) · [테스트용 모델 설정 코드](backend/src/main/java/com/example/gateway/config/GatewayPipelineConfig.java)

[모델 호출 실패 처리 코드](backend/src/main/java/com/example/gateway/resilience/FallbackChain.java) · [첫 호출 실패 후 다른 제공자를 시도하는 테스트](backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)

## 왜 만들었나

LLM을 쓰는 서비스가 여러 개라면 모델을 선택하는 방법이나 호출 한도, 캐시, 입력과 출력 검사, 사용량 기록을 서비스마다 구현해야 합니다. 같은 규칙을 적용하고 싶어도 코드가 흩어져 관리하기 어렵습니다. 그래서 게이트웨이를 두고 모델 선택이나 호출 규칙을 한곳에서 바꿀 수 있도록 했습니다.

## 구조

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/readme-architecture-light.svg">
  <img alt="AI Gateway 요청 흐름: 조직 확인부터 응답과 사용량 기록까지의 흐름입니다. 기본 구성은 테스트용 모델을 사용하며, 상용 모델 API는 연동하지 않았습니다." src="docs/assets/readme-architecture-dark.svg">
</picture>

API 키는 해시값으로 조회해 조직을 구분합니다. 요청 본문과 조건이 같은 캐시를 먼저 찾고, 필요하면 입력이 비슷한 캐시를 조회합니다. 모델을 호출할 때는 선택 정책과 장애 대응 규칙을 각각 적용하고, 응답은 JSON 또는 SSE(서버가 이벤트 형태로 데이터를 보내는 방식)로 반환합니다.

<details>
<summary>텍스트로 흐름 보기</summary>

```text
Bearer API 키 -> SHA-256 조회 -> 조직 식별
채팅 요청     -> 요청·토큰 예산 -> 입력 검사
              -> 정확 일치 캐시 -> 유사도 캐시
              -> 고정·비용·지연·가중치 기반 모델 선택
              -> 테스트 모델 -> 회로 차단·재시도·후보 전환
              -> 출력 검사 -> 사용량 기록 -> JSON 또는 SSE 응답
```

</details>

- API 키 원문을 저장하지 않고 SHA-256 해시값을 조회해 조직을 확인합니다.
- 똑같은 요청 캐시는 조직, 정규화한 입력, 모델 별칭, `max_tokens`, 도구 설정이 모두 같을 때만 재사용합니다.
- 유사도 캐시도 조직이나 응답 조건이 다르면 기존 응답을 재사용하지 않습니다.
- 모델을 선택하는 규칙과 호출 실패 시 다른 모델을 시도하는 규칙을 분리했습니다.

### 요청 흐름

요청이 들어오면 API 키로 조직을 확인하고, 사용량 한도와 입력을 검사합니다. 캐시를 먼저 조회하고, 재사용할 응답이 없으면 모델을 골라 호출합니다. 실패하면 정해진 후보와 재시도 한도 안에서 다른 모델을 시도합니다. 응답을 보내기 전 출력도 검사하고 사용량과 추정 비용을 기록합니다.

<details>
<summary>텍스트로 흐름 보기</summary>

```text
Auth → Quota → Guardrail → Cache → Router → Dispatch → Fallback → Guardrail → Record
```

</details>

### 기능

- 모델 선택과 대체: 비용, 응답 시간, 고정 순서 또는 가중치에 따라 모델을 고르고, 호출에 실패하면 다른 후보를 시도합니다.
- 조직별 할당량: 조직마다 요청 수, 토큰, 비용 한도를 따로 둡니다.
- 캐시: 같은 요청의 응답을 재사용하고, 비슷한 질문은 입력의 유사도를 비교해 찾습니다. 조직이 다르면 캐시를 공유하지 않습니다.
- 입출력 검사: 모델을 부르기 전에 입력을, 응답을 돌려주기 전에 출력을 검사합니다.
- 사용량 기록: 요청, 토큰, 지연 시간, 추정 비용을 남깁니다.
- 그 밖에: JSON 및 SSE 형식의 응답, 장애가 반복되는 모델 제공자의 호출을 잠시 차단하는 서킷 브레이커, 요청을 가중치에 따라 나누는 A/B 라우팅을 지원합니다. 캐시 무효화, 도구 호출 전달, 비동기 배치 기능도 구현했습니다.

### 기술 구성

기본 실행과 테스트에는 Java 21, Spring Boot WebFlux와 메모리 저장소를 사용합니다. 모델 응답과 입력의 유사도를 계산하기 위한 임베딩은 테스트용 코드로 생성하므로 실제 모델 API에 연결할 필요가 없습니다.

Redis와 PostgreSQL·pgvector를 위한 구성과 코드도 포함돼 있습니다. 모델 제공자는 테스트용 구현을 사용합니다.

## 설계 선택과 이유

- **모델을 고르는 기준과 실패한 뒤의 처리를 분리했습니다.** 비용이나 응답 속도로 모델을 고르는 규칙을 바꿔도, 남은 후보와 재시도 한도를 확인하는 규칙은 그대로 적용합니다.
- **응답은 같은 조직에서만 재사용합니다.** 질문이 같거나 비슷해도 조직이나 모델·응답 조건이 다르면 캐시를 공유하지 않습니다. 캐시에서 꺼낸 응답도 돌려주기 전에 출력 검사를 다시 합니다.

## 실패 상황별 결과

| 상황 | 결과 |
|---|---|
| API 키가 없거나 비활성 상태임 | 조직을 인증하지 못하므로 요청을 거절합니다 |
| 역할, 본문, 토큰 범위, 도구 조합이 잘못됨 | 모델을 부르기 전에 400으로 거절합니다 |
| 요청 수, 토큰, 비용 한도를 초과함 | 사용량 한도를 추가로 차감하지 않고 모델도 호출하지 않습니다 |
| 먼저 선택한 모델을 호출하다 실패함 | 장애로 호출이 차단된 제공자는 건너뜁니다. 남은 후보가 있고 재시도 한도에 이르지 않았으면 다른 모델을 호출합니다. 더 시도할 수 없으면 실패로 처리합니다 |
| 같은 입력을 가중치에 따라 분배 | 같은 입력은 동일한 가중치 구간에 배정되고 후보 순서도 유지됩니다 |
| 캐시 재사용 | 조직, 모델 별칭, 토큰 한도, 도구 설정이 다르면 공유하지 않습니다 |
| 캐시 정책이 바뀜 | 저장할 때 통과한 응답도 돌려주기 직전에 출력 검사를 다시 거칩니다 |

## 검증과 한계

### 확인한 방법

| 검증 | 확인한 내용 |
|---|---|
| 기본 테스트 | Docker 없이 요청 처리 순서와 인증, 캐시 재사용, 사용량 제한, 입출력 검사, 모델 호출 실패 처리, SSE 응답을 확인 |
| Redis 통합 테스트 | 사용량 한도 및 비용 예산의 저장과 동시 갱신을 실제 Redis에서 확인 |
| 인증 | API 키가 없거나 잘못되면 거절하고, 올바르면 조직 정보를 전달하는지 `ApiKeyAuthFilterTest`에서 확인 |
| 캐시 분리 | 같은 요청을 찾는 캐시와 비슷한 요청을 찾는 캐시가 모두 조직과 응답 조건별로 분리되는지 확인 |
| 장애 대응 범위 | `FallbackChainTest`에서 재시도를 멈추는 조건, 모든 후보 호출 실패, 빈 응답 처리 확인 |
| CI | PR과 `main` push마다 Java 21 전체 테스트, Testcontainers를 이용한 Redis 테스트, 정적 웹 검사를 실행 |

### 대표 코드와 테스트

- [모델 호출 실패 처리 코드](backend/src/main/java/com/example/gateway/resilience/FallbackChain.java)에서 호출 오류에 따라 다음 후보로 넘어가거나 중단하는 기준을 확인할 수 있습니다.
- [대체 호출과 재시도 한도 테스트](backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)는 다음 제공자가 응답했을 때와 후보를 모두 시도했을 때의 결과를 확인합니다.

### 해 보지 않은 것

- 기본 모델과 임베딩은 테스트용 구현입니다. 실제 OpenAI나 Anthropic의 API를 호출하거나 모델 품질을 검증하지 않았습니다.
- Chat Completions 필드 일부와 메모리 배치 API만 지원하고, 여러 턴 대화 상태는 따로 저장하지 않습니다.
- SSE는 완성된 응답을 나눠 보내도록 구현했습니다. 실제 모델이 생성하는 토큰을 실시간으로 중계하는 것은 아닙니다.
- 기본 캐시, 사용량 제한, 배치, 요청 기록은 메모리에 있어서 재시작하면 사라집니다.
- PostgreSQL, Redis, Nginx의 Compose 구성은 설정만 확인했습니다. 대규모 부하, 고가용성, 실제 과금 연동은 해 보지 않았습니다.

[웹 포트폴리오에서 프로젝트 상세 보기](https://cyson21.github.io/projects/ai-gateway/)

## 실행

아래 명령 블록은 각각 저장소의 최상위 폴더에서 시작합니다. 백엔드 테스트에는 Java 21과 Maven이 필요합니다. 첫 번째 명령은 Docker가 필요한 Redis 테스트를 제외합니다.

```bash
cd backend
mvn -B test -Dtest='!Redis*'
```

Docker가 있으면 Redis 통합 테스트를 따로 돌리고 `Skipped: 0`인지 확인합니다.

```bash
cd backend
mvn -B test -Dtest='Redis*'
```

관리 화면은 외부 패키지 없이 Node.js 기본 기능과 고정 데이터만 씁니다.

```bash
cd web
npm run build
npm test
```
