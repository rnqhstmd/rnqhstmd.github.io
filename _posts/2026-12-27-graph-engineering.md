---
layout: post
title: "그래프 엔지니어링: 루프 다음으로 나온 말"
date: 2026-12-27
categories: [claude-code, architecture]
tags: [ai, graph-engineering, agent]
---

[루프 엔지니어링](/posts/loop-engineering/) 다음으로 나온 말입니다. 루프가 에이전트 하나를 반복시키는 것이라면, 그래프는 **여러 에이전트가 일을 나누고 넘겨받는 구조**를 설계합니다. 에이전트가 점이고, 작업과 상태가 오가는 길이 선입니다.

2026년 7월 18일쯤 퍼졌습니다. Peter Steinberger가 개발자들이 루프에서 그래프로 넘어갔는지 묻는 글을 올린 것이 계기였습니다 [1]. 2026년 12월에 찾아본 범위에서는 그다음으로 자리 잡은 말은 없었습니다.

## 루프인지 그래프인지 가르는 기준

WeScale의 구분이 쓸모 있습니다. **같은 결과물에 동시에 쓰는 에이전트가 여럿인가**를 봅니다 [2].

- 하나가 쓰고 나머지는 읽고 검토만 한다 → 루프
- 여럿이 따로 PR을 만들고 CI에서 합친다 → 루프 여러 개
- 여럿이 같은 코드에 나눠 쓰고, 누가 무엇을 할지 미리 설계했다 → 그래프

대부분의 팀은 아직 위의 두 가지로 충분합니다.

## 구조를 바꾸자 충돌이 줄었다

Cursor가 7월 20일에 공개한 실험이 가장 구체적입니다 [3]. SQLite를 835쪽짜리 설명서만 보고 Rust로 다시 만드는 과제였습니다. 모델과 시간은 똑같이 두고 에이전트를 엮는 방식만 바꿨습니다.

| | 이전 방식 | 새 방식 |
|---|---|---|
| 병합 충돌 | 7만 건을 넘겨 중간에 멈춤 | 4시간 동안 1천 건 미만 |
| 가장 많이 부딪힌 파일 | 7,771건 | 47건 |

새 방식은 계획하는 에이전트와 구현하는 에이전트를 나누고, 충돌은 제삼의 에이전트가 풀게 했습니다. 회사가 자기 제품으로 한 실험이고 조합도 네 가지뿐이라, 수치보다 방향을 참고할 만합니다.

## 새로운 것인가

점과 선, 상태 기계로 일을 나누는 방법은 워크플로 엔진이 오래전부터 해 온 일입니다. 백엔드에서 겪는 문제도 그대로 나옵니다.

| 그래프에서 생기는 문제 | 익숙한 이름 |
|---|---|
| 두 에이전트가 같은 파일을 고친다 | 경쟁 상태, 락 |
| 중간에 하나가 죽는다 | 재시도, 멱등성 |
| 앞 작업이 끝나야 시작한다 | 의존성 그래프, 위상 정렬 |
| 여러 결과를 하나로 합친다 | 병합, 보상 처리 |

다른 점은 각 단계의 결과가 매번 달라질 수 있다는 것입니다. 같은 모델끼리 서로 검토하면 같은 착각을 함께 통과시킬 수도 있습니다. 그래서 선과 선 사이에는 테스트처럼 답이 정해진 검사를 두는 편이 좋습니다.

## 해 본 것에서

[focus-mate](https://github.com/rnqhstmd/focus-mate)에서 작업마다 먼저 끝나야 하는 작업을 적고, 동시에 할 수 있는 묶음을 뽑아 진행했습니다 [4]. 사람이 직접 그린 작은 그래프였습니다. 의존 관계가 없어도 같은 파일을 만지면 순서대로 합쳐야 했고, 작업마다 폴더와 빌드 결과를 따로 둬야 했습니다. 자세한 내용은 [여러 에이전트로 일하기](https://github.com/rnqhstmd/ai-dev-notes/blob/main/ai/multi-agent.md)에 있습니다.

## 출처

1. [Graph engineering: What comes after loop engineering](https://allthingsopen.org/articles/graph-engineering-ai-agents), All Things Open, 2026-11-23
2. [After Loop Engineering: Is Graph Engineering the Next Ring?](https://blog.wescale.fr/en/after-loop-engineering-is-graph-engineering-the-next-ring), WeScale, 2026-11-25 수정본
3. [Agent swarms and the new model economics](https://cursor.com/blog/agent-swarm-model-economics), Cursor, 2026-07-20
4. [focus-mate 작업 계획](https://github.com/rnqhstmd/focus-mate/blob/main/.dev/plan.md)
