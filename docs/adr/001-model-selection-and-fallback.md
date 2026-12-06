# ADR 001. 모델 선택과 실패 후 처리를 나눈다

상태: 채택 · 현재 구현을 기준으로 정리

## 배경

비용이 낮은 모델을 먼저 부를지, 응답이 빠른 모델을 먼저 부를지는 서비스마다 다를 수 있다. 그 기준을 바꾼다고 실패 후 몇 번 더 호출할지까지 다시 정할 필요는 없다.

## 결정

선택 정책은 사용 가능한 모델 후보를 고르고 호출 순서를 정한다. 호출 단계는 그 순서를 받아 성공하면 멈추고, 실패하면 남은 후보와 시도 한도를 확인한다. 장애가 반복된 제공자는 잠시 호출하지 않는다.

## 대안과 장단점

- 선택 정책마다 실패 처리를 두면 한곳에서 흐름을 읽을 수 있지만, 새 정책을 추가할 때 시도 한도와 후보 전환 규칙이 어긋날 수 있다.
- 후보를 끝까지 모두 시도하면 응답을 얻을 기회는 늘지만, 장애 시 호출과 대기가 길어질 수 있다. 후보 순서와 호출 단계를 나누면 둘 사이에 목록을 전달해야 하는 대신 실패 규칙을 공통으로 적용할 수 있다.

## 확인 근거

[기본 모델 설정](../../backend/src/main/java/com/example/gateway/config/GatewayPipelineConfig.java) · [모델 후보 선택 코드](../../backend/src/main/java/com/example/gateway/router/PolicyRouter.java) · [후보 전환 코드](../../backend/src/main/java/com/example/gateway/resilience/FallbackChain.java) · [첫 호출 실패 후 다음 후보가 성공하는 테스트](../../backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)

기본 구성은 테스트용 제공자 두 개를 쓴다. 상용 모델 연동이나 실제 제공자의 장애·요금은 검증하지 않았다.

[README의 설계 설명](../../README.md#설계-선택과-이유)
