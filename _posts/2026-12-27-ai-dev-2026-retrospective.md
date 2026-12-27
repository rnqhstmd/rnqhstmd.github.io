---
layout: post
title: "2026년, AI와 개발하며 바뀐 것들"
date: 2026-12-27
categories: [retrospective]
tags: [ai, claude-code, codex, harness-engineering, tdd]
---

올해 만든 프로젝트의 커밋과 설계 문서를 다시 읽었습니다. 코드를 쓰는 방식보다 확인하는 방식이 더 많이 바뀌어 있었습니다. 그중 몇 가지를 시기순으로 적습니다.

## main에 커밋하지 말라고 적어뒀는데 무시됐다

3월에 반복하던 개발 순서를 묶어 Claude Code 플러그인 [뚝딱](https://github.com/rnqhstmd/ttuk-ttak)을 만들었습니다. 규칙 문서에 "main에 직접 커밋하지 말 것"이라고 적어 두었는데, 대화가 길어지자 무시됐습니다.

결국 명령이 실행되기 전에 검사하는 훅으로 옮겼습니다. 강제 푸시처럼 되돌리기 어려운 건 훅에서 막고, 문서에는 판단이 필요한 것만 남겼습니다. 자세한 구조는 [하네스 엔지니어링](/posts/harness-engineering/)에 썼습니다.

훅도 한 번에 되지는 않았습니다. `git commitstats`처럼 이름만 비슷한 명령까지 막아서, 4월에 고치고 훅 테스트를 붙였습니다.

## 벌크헤드를 넣었는데 커넥션 풀을 못 지킨다

5월에는 데이트 지도 앱 [wherewego](https://github.com/rnqhstmd/wherewego)에 벌크헤드를 넣었습니다. 로그인이 몰려도 커넥션 풀이 바닥나지 않게 하려던 것이고, 테스트도 통과했습니다.

그런데 Codex에 리뷰를 맡겼더니 위치가 틀렸다고 했습니다. 벌크헤드가 `@Transactional` 메서드 안에 있었는데, 스프링은 메서드 본문보다 먼저 커넥션을 가져옵니다. 풀이 바닥나면 벌크헤드에 닿기도 전에 예외가 납니다.

```text
잘못  트랜잭션 시작(커넥션 획득) → 벌크헤드 → 저장
맞음  벌크헤드 → 트랜잭션 시작(커넥션 획득) → 저장
```

바로 호출하는 쪽으로 옮겼습니다. 테스트가 통과했던 건 테스트 환경에서 `@Transactional`이 아무 일도 하지 않았기 때문입니다.

## 계획 한 단계에 TDD 사이클이 아홉 번

8월에 만든 iOS 앱 [soozip](https://github.com/rnqhstmd/soozip)은 계획의 한 단계에 TDD 사이클이 6~9번 들어갔습니다. 시작할 때마다 어디부터 할지 다시 정해야 해서, 한두 번이면 끝나는 크기로 다시 나눴습니다.

10월 [focus-mate](https://github.com/rnqhstmd/focus-mate)에서는 작업마다 먼저 끝나야 하는 작업을 적고, 동시에 할 수 있는 것끼리 묶었습니다. 그래도 같은 파일을 만지는 작업은 순서대로 합쳐야 했습니다.

## 되돌아보며

Anthropic이 1월에 낸 [보고서](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026)에 따르면 개발자는 일의 약 60%에 AI를 쓰지만, 완전히 맡기는 일은 0~20%입니다. 올해 제가 만든 것도 대부분 그 사이에서 결과를 확인하는 장치였습니다.

달마다 한 일과 주제별 노트는 [ai-dev-notes](https://github.com/rnqhstmd/ai-dev-notes)에 모았습니다. 이벤트 소싱, CRDT, 장애 주입 테스트처럼 여기에 적지 않은 내용도 있습니다.
