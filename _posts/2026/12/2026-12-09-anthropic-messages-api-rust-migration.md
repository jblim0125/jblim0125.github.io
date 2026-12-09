---
layout: post
title: "Anthropic은 Messages API를 어떻게 Rust로 옮겼나"
author: jblim0125
date: 2026-12-09
category: 2026
tags: [Rust, Python, API, Testing, AI]
mermaid: true
---

## 요약

Anthropic은 Claude의 Messages API를 Python에서 Rust로 옮기면서 요청당 CPU 사용량을 약 **70%** 줄였다. 고객의 Claude Code 요청에서 첫 토큰을 받기까지 걸리는 시간의 중앙값도 약 **20%** 줄었다. 서비스 운영과 기능 개발은 전환 중에도 이어졌다.

Rust 구현은 테스트의 약 **98%**를 통과했지만, 초기 운영 트래픽에서 모델 호출 전 입력이 일치한 비율은 약 **25%**였다. 팀은 실제 요청을 두 구현에 통과시키고 모델은 한 번만 호출했다. 두 구현이 같은 토큰을 받아 응답을 조립하도록 하자, 모델이 매번 다르게 답할 수 있다는 변수와 API 구현 차이를 분리할 수 있었다. [Anthropic 원문 — Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)

## 요청 한 건에서 무엇이 달라질 수 있나

Messages API는 요청을 검증하고, 모델이 읽을 프롬프트를 구성한다. 모델이 토큰을 생성하면 API는 토큰을 텍스트나 도구 호출 등의 응답으로 조립해 스트리밍하고 사용량을 계산한다. Anthropic은 처음에 모델 출력을 파싱하는 부분만 Rust로 옮겼다. CPU 사용량은 약 8~10% 줄었지만 토큰마다 Python과 Rust의 경계를 세 번 오가야 했다.

원문에 나온 사례가 도구 호출 JSON의 이모지다. Rust는 이모지를 그대로 썼고 Python은 유니코드 이스케이프로 표현했다. JSON을 파싱하면 같은 문자열이지만, 그 JSON 텍스트 자체를 프롬프트에 포함하면 모델이 받는 입력은 달라진다. HTTP 상태 코드가 `200`이고 최종 답변이 그럴듯해 보여도 이 차이는 남는다. 프롬프트를 만드는 단계에서 결과를 비교해야 원인을 빠르게 좁힐 수 있다.

테스트 통과율과 운영 일치율은 분모도 다르다. 예를 들어 가상의 테스트 100개 중 한 개만 실패해도, 그 테스트가 다루는 옵션을 실제 고객 요청의 절반이 사용한다면 운영에서는 요청 두 건 중 한 건에서 차이가 날 수 있다. 테스트 통과율은 준비한 사례의 결과를 알려주고, 운영 일치율은 실제 사용 패턴에서 차이가 얼마나 자주 나타나는지 알려준다.

## 모델은 한 번만 실행하고 양쪽을 비교한다

섀도 트래픽(shadow traffic)은 고객에게 응답하는 경로를 유지하면서, 같은 요청을 새 구현에도 보내 동작을 비교하는 방식이다. Anthropic은 모델 호출 전에는 검증 결과와 프롬프트 구성 등을 비교했다. 호출 뒤에는 운영 경로에서 생성한 토큰을 Rust 구현에 재생해 응답 처리를 비교했다. 고객의 사용 한도와 요금에도 요청이 한 번만 반영되도록 했다.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 24
    rankSpacing: 38
    padding: 10
---
flowchart TB
    accTitle: Python과 Rust의 섀도 트래픽 비교
    accDescr: 같은 요청을 두 구현에 보내 검증 결과와 프롬프트를 비교한다. Python 경로에서만 모델을 호출하고 생성된 토큰을 Rust에 재생해 응답과 사용량을 비교한다. 고객 응답과 과금은 Python 경로에서 처리한다.

    request(["실제 고객 요청"])
    request --> pythonInput["Python 운영 경로<br/>요청 검증 · 프롬프트 구성"]
    request -->|"같은 요청 복제"| rustInput["Rust 섀도 경로<br/>요청 검증 · 프롬프트 구성"]

    pythonInput -.-> inputCheck(["입력 비교<br/>검증 결과 · 프롬프트"])
    rustInput -.-> inputCheck
    pythonInput --> model["Claude 모델 호출 · 1회"]

    model -->|"생성 토큰"| pythonOutput["Python 응답 처리<br/>스트리밍 · 사용량 계산"]
    model -->|"같은 토큰 재생"| rustOutput["Rust 응답 처리<br/>스트리밍 · 사용량 계산"]
    pythonOutput -.-> outputCheck(["출력 비교<br/>응답 스트림 · 사용량"])
    rustOutput -.-> outputCheck
    pythonOutput --> customer(["고객 응답 · 과금 1회"])

    classDef python fill:#e8f1fc,stroke:#3869a2,color:#102a43
    classDef rust fill:#fff1e5,stroke:#a34e1d,color:#44240f
    classDef comparison fill:#eee9fb,stroke:#6854a4,color:#2b1d59
    class pythonInput,pythonOutput python
    class rustInput,rustOutput rust
    class inputCheck,outputCheck comparison
    linkStyle default stroke:#64748b,stroke-width:1.7px
```

실선은 요청과 응답의 흐름을, 점선은 두 구현의 결과를 대조하는 지점을 나타낸다.

예를 들어 두 API에 동일한 도구 호출 토큰을 넣었는데 한쪽 스트림에서만 도구 호출이 빠진다면, 모델이 어떤 답을 골랐는지 따질 필요 없이 응답 처리부터 살펴볼 수 있다. 같은 원리로 모델 호출 전 프롬프트가 다르면, 고객에게 전달된 답변이 우연히 비슷하더라도 입력 처리에서 확인할 문제가 생긴다. 하나의 최종 응답만 보면 뒤섞이는 두 질문을, 모델 호출을 경계로 따로 확인할 수 있다.

## 고객 본문 없이 차이를 재현한다

비교 과정에서는 처음 달라진 단계와 프롬프트 조각, 차이가 시작된 바이트 위치, 양쪽 길이 등을 기록했다. 이렇게 만든 불일치 지문으로 반복되는 차이를 묶었다. Claude 에이전트는 지문을 단서로 삼아 합성 요청이나 모델 응답을 직접 만들어 재현을 시도했다.

가령 `프롬프트 조립 · 세 번째 조각 · 42번째 바이트 · 길이 동일`이라는 기록이 있다고 하자. 이 기록만으로는 어떤 문자열이 들어갔는지, 두 키의 순서가 바뀌었는지 알 수 없다. 대신 해당 조각을 만드는 코드부터 읽고, 키 순서가 결과에 영향을 주는 합성 입력을 만들어 볼 수 있다. 재현됐다면 그 입력을 회귀 테스트에 남겨, 이후에 같은 문제가 돌아왔을 때 운영 트래픽을 기다리지 않고도 감지할 수 있다.

## 로컬 검사, 코드 리뷰, 운영 검증이 맡은 역할

에이전트는 로컬에서 빠르게 가설을 시험하고 수정안을 냈다. 엔지니어가 코드를 검토한 뒤에는 변경 전후 빌드에서 비슷한 조건의 운영 요청을 비교해 불일치가 사라졌는지 확인했다. 반복되는 리뷰 지적은 에이전트 지침이나 자동 검사에도 반영했다.

이 사례에서 세 단계가 확인하는 것은 서로 다르다. 로컬 검사는 내가 만든 입력에서 차이가 재현되고 수정되는지 확인한다. 코드 리뷰는 그 수정이 서비스의 설계와 맞는지 판단한다. 운영 검증은 실제 고객이 사용하는 여러 요청 조합에서도 차이가 줄었는지 확인한다. 기존 시스템을 교체할 때는 이 세 가지 질문에 어떤 증거로 답할지 정해 두면, 테스트가 통과했다는 사실을 배포 결정에 어떻게 써야 할지 분명해진다.
