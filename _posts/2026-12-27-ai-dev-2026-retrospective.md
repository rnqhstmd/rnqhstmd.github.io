---
layout: post
title: "2026년, AI와 개발하며 바뀐 것들"
date: 2026-12-27
categories: [retrospective]
tags: [ai, claude-code, codex, harness-engineering, tdd]
---

올해 만든 프로젝트의 커밋과 설계 문서를 다시 읽었습니다. 코드를 쓰는 방식보다 **확인하는 방식**이 더 많이 바뀌어 있었습니다. 시기별로 세 가지만 적어 봅니다.

## 3월: 부탁하지 말고 막기

반복하던 개발 순서를 묶어 Claude Code 플러그인 [뚝딱](https://github.com/rnqhstmd/ttuk-ttak)을 만들었습니다. 규칙 문서에 "main에 직접 커밋하지 말 것"이라고 적어 두었는데, 대화가 길어지자 무시됐습니다.

그래서 명령이 실행되기 전에 검사하는 훅으로 옮겼습니다. 그 뒤로는 어기면 되돌리기 어려운 것은 훅으로 막고, 판단이 필요한 것만 문서에 적습니다. 자세한 구조는 [하네스 엔지니어링](/posts/harness-engineering/)에 썼습니다.

## 5월: 쓴 쪽과 따지는 쪽 나누기

데이트 지도 앱 [wherewego](https://github.com/rnqhstmd/wherewego)에서 로그인이 몰려도 커넥션 풀이 바닥나지 않게 벌크헤드를 넣었습니다. 테스트도 통과했습니다.

그런데 다른 모델에게 리뷰를 맡기자 순서가 틀렸다고 했습니다. 벌크헤드가 `@Transactional` 메서드 안에 있어서, 커넥션을 이미 얻은 다음에야 동작하고 있었습니다.

```text
잘못  트랜잭션 시작(커넥션 획득) → 벌크헤드 → 저장
맞음  벌크헤드 → 트랜잭션 시작(커넥션 획득) → 저장
```

테스트가 통과한 이유는 테스트 환경에서 `@Transactional`이 아무 일도 하지 않았기 때문입니다. 코드를 쓴 쪽은 자기 가정을 다시 의심하지 않는다는 걸 이때 봤습니다.

## 8월과 10월: 일을 작게 나누기

iOS 앱 [soozip](https://github.com/rnqhstmd/soozip)에서는 계획의 한 단계에 TDD 사이클이 6~9번 들어갔습니다. 한두 번이면 끝나는 크기로 다시 나눴더니 어디서부터 할지 매번 고민하지 않아도 됐습니다.

[focus-mate](https://github.com/rnqhstmd/focus-mate)에서는 작업마다 먼저 끝나야 하는 작업을 적고, 동시에 할 수 있는 것끼리 묶었습니다. 의존 관계가 없어도 같은 파일을 만지면 결국 순서대로 합쳐야 했습니다.

## 업계도 비슷한 곳을 보고 있었다

Anthropic이 1월에 낸 [보고서](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026)에 따르면 개발자는 일의 약 60%에 AI를 쓰지만, 완전히 맡기는 일은 0~20%입니다. 나머지는 사람이 확인합니다.

올해 제가 만든 것도 대부분 그 확인을 덜 힘들게 하는 장치였습니다. 훅, 교차 리뷰, 먼저 실패하는 테스트가 모두 그렇습니다.

## 정리한 곳

달마다 한 일과 주제별 노트는 [ai-dev-notes](https://github.com/rnqhstmd/ai-dev-notes)에 모았습니다. MCP와 Skills, 이벤트 소싱, CRDT, 장애 주입 테스트도 거기에 있습니다.
