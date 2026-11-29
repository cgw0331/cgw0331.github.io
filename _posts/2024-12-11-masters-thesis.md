---
layout: post
title: 석사 졸업 논문
date: 2024-12-11 12:00:00+0900
description: 마스크 기반 다중 목적 최적화와 VAE 기반의 신약 디자인.
tags: ms
categories: research
published: false # 🚧 draft: not built, not on the live site
---

🚧 초안입니다. 정리 중이에요.

- **제목**: 마스크 기반 다중 목적 최적화와 변분 오토인코더 기반의 신약 디자인
- **영문 제목**: Variational AutoEncoder with Mask-Guided Multi-Objective Optimization for De Novo Drug Design

## 핵심 아이디어

SMILES 대신 **SELFIES**를 써서 생성된 문자열이 항상 유효한 분자가 되게 했습니다. 그 위에 GRU 기반 VAE로 연속적인 잠재 공간을 만들고, **마스크 풀링 계층**을 넣어 어떤 잠재 차원이 어떤 속성과 관련 있는지를 학습시켰습니다.

마스크는 Gumbel-Softmax로 0/1 이산값이 되게 하되 역전파가 가능하도록 했습니다. 다만 로짓을 그대로 넣으면 sigmoid 출력이 0이나 1에 가까워질 때 발산해서, 오즈(odds) 값을 대신 썼습니다.

최적화할 때는 마스크를 그냥 곱하지 않고 **오즈 값을 gradient의 가중치로** 썼습니다. 마스크를 곱해버리면 0인 차원이 완전히 배제되어 수렴이 느려지고, 마스크가 아직 학습하지 못한 관계를 잃어버리기 때문입니다.

## 결과

BCL-2, BCL-W, BCL-XL 세 단백질을 동시에 최적화한 실험과, BCL-2에 QED·SAscore를 더한 실험 모두에서 마스크를 쓴 쪽이 가장 좋았습니다.

| | BCL-2 | BCL-W | BCL-XL | QED | SAscore |
|---|---|---|---|---|---|
| Mask | 8.22 | 7.31 | 7.74 | 0.38 | 2.44 |
| Basic | 8.08 | 7.19 | 7.41 | 0.36 | 2.50 |
| Random | 5.68 | 5.54 | 5.62 | 0.31 | 3.08 |

단백질 친화력만 최적화하면 구조가 복잡한 분자가 나왔는데, 약물성 지표를 같이 넣으면 친화력을 유지하면서도 구조가 단순해졌습니다.

<!-- TODO: 모델 도식, 생성된 분자 그림 추가 -->
