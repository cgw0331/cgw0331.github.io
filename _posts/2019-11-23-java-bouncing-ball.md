---
layout: post
title: 자바 애니메이션 과제 - 공 튀기기
date: 2019-11-23 12:00:00+0900
description: 1학년 2학기 자바프로그래밍2에서 Swing과 Timer로 만든 공 튀기기 애니메이션.
tags: bs
categories: dev
published: false # 🚧 draft: not built, not on the live site
---

🚧 초안입니다. 정리 중이에요.

1학년 2학기 자바프로그래밍2 수업의 애니메이션 과제입니다. `JComponent`를 상속한 `BallComponent`를 만들고, `Timer`로 30ms마다 화면을 다시 그리는 구조였습니다.

상수로 잡아둔 값들:

- 컴포넌트 크기 400 × 300
- 바닥 두께 30
- 애니메이션 간격 30ms
- 공 지름 16, 초기 위치 (20, 20)
- 중력 계수 1.0, 감쇄 계수 2.0

공이 바닥에 닿을 때마다 속도에 감쇄 계수를 적용해서 점점 낮게 튀다가 멈추게 만들었습니다.

<!-- TODO: 전체 코드와 실행 화면 추가 -->
