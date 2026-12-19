<div align="center">

<a href="https://hayoung-create.github.io/Joseon_Essay_Contest/"><img src="images/readme/hero.svg" width="100%" alt="조선논술대전: 서당에서 배우고 과거시험에서 겨루는 AI 논술 학습 앱. 박하영, 논제를 내고 글을 읽고 길을 여는 일"/></a>

### 🌐 [프로젝트 페이지 바로가기](https://hayoung-create.github.io/Joseon_Essay_Contest/)

<img src="https://img.shields.io/badge/LLM-A.X_4.0_Light_+_QLoRA-B33A2B?style=flat-square" alt="LLM: A.X 4.0 Light, QLoRA"/>
<img src="https://img.shields.io/badge/OCR-KoHandOCR-5A2E22?style=flat-square" alt="OCR: KoHandOCR"/>
<img src="https://img.shields.io/badge/서버-FastAPI_·_MCP-C9A227?style=flat-square" alt="서버: FastAPI, MCP"/>
<img src="https://img.shields.io/badge/앱-React_+_TypeScript-2F5D62?style=flat-square" alt="앱: React, TypeScript"/>

[🎬 소개 영상](https://www.youtube.com/watch?v=qfXVBATKFz0) · [📑 발표자료](docs/presentation.pdf) · [💻 내가 쓴 코드](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung) · [🤝 팀 저장소](https://github.com/gonggong77/josunEssayContest)

</div>

## 一. 호패(號牌) ― 박하영이 맡은 일

> **2인 팀 프로젝트** · 문제생성 LLM, 손글씨 OCR, 메모봇, AI 서버와 앱 연결 담당

<img src="images/readme/hopae.svg" width="100%" alt="박하영의 호패와 맡은 일 여섯 가지"/>

학생이 **논제를 받는 순간부터 글을 내는 순간까지** 쓰는 AI 기능을 맡았습니다.
데이터 구축, 모델 학습과 평가, API 서버, 앱 화면 연결까지 이어서 개발했습니다.

| 맡은 기능 | 핵심 결과 | 한 일 |
|---|---|---|
| **[문제생성 LLM](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/question_gen)** | 서비스 형식 준수<br/>**0/30 → 30/30** | 학습 데이터 1,100행을 만들고 A.X 4.0 Light(7B)를 QLoRA로 파인튜닝 |
| **[손글씨 OCR](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/ocr)** | 틀린 맞춤법을 쓴 그대로 읽기<br/>**8/20 → 16/20** | 여러 모델을 비교해 교체하고, 글줄이 뒤섞이거나 빠지는 문제 해결 |
| **[메모봇](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/memo)** | 답해야 할 질문을 잘못 거절<br/>**0/65** | 국어사전·위키백과를 근거로 배경지식만 답하고, 대필 요청은 거절 |
| **[AI API 서버](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/server) · 앱 연결** | **세 기능을 서버 하나로** | FastAPI 서버를 만들고 서당·과거시험·사진 제출 화면에 연결 |
| **[논제 데이터](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/data/chaekmun)** | **책문 72문항** | 조선 과거시험 문제를 현대어로 풀고 유형을 붙여 매주 바뀌는 논제로 구성 |
| **[인트로](https://github.com/gonggong77/josunEssayContest/tree/main/hayoung/intro) · 화면 · 영상** | 기획부터 제작까지 | 과거길 애니메이션, 서당·메모봇·답안 이력 화면, 소개 영상 |

<table>
<tr>
<td align="center" width="33%"><img src="images/topic.jpg" alt="뉴스로 만든 논제 추천 화면"/><br/><b>문제생성 LLM</b><br/><sub>뉴스로 만든 논제와 출처</sub></td>
<td align="center" width="33%"><img src="images/ocr.jpg" alt="손글씨 인식 결과를 확인하는 화면"/><br/><b>손글씨 OCR</b><br/><sub>읽은 글을 확인하고 제출</sub></td>
<td align="center" width="33%"><img src="images/memo.jpg" alt="메모봇이 답한 메모 화면"/><br/><b>메모봇</b><br/><sub>출처와 함께 남는 배경지식</sub></td>
</tr>
</table>

<img src="images/readme/divider.svg" width="100%" alt=""/>

## 二. 과거길 ― 학생이 걷는 여섯 걸음

<img src="images/readme/gwageo-road.svg" width="100%" alt="과거길: 논제 받기와 글쓰기는 박하영, 채점과 스승의 수업은 이현경, 고쳐 쓰기와 과거시험은 함께"/>

<img src="images/readme/divider.svg" width="100%" alt=""/>

## 三. 장원급제 답안 ― 이렇게 풀었습니다

### 1. 문제생성 LLM: 안 되는 부분만 골라 학습
- **문제:** 기본 모델은 긴 글로 답해서 앱이 논제를 꺼낼 수 없었습니다.
- **판단:** 요청 이해는 프롬프트만으로 충분해(분야 판단 81/81), 논제 쓰기만 파인튜닝했습니다.
- **결과:** 형식 검사에서 떨어진 논제가 **42/54 → 1/60**으로 줄었습니다. 정책브리핑 뉴스 검색을 MCP 도구로 만들어, 최신 이슈 논제에 출처도 붙입니다.

### 2. 손글씨 OCR: 학생의 실수를 지우지 않는 모델로 교체
- **문제:** 맞춤법도 채점해야 하는데, 비전 언어 모델이 틀린 글자 20곳 중 10곳을 고쳐 읽었습니다.
- **판단:** 지시문을 바꿔도 그대로여서, 글자만 읽는 KoHandOCR로 바꿨습니다.
- **결과:** 글자 오류율 **1.4%**, 한 장당 **1.79초 → 0.34~0.41초**. <sub>(직접 쓴 답안 사진 5장 기준)</sub>

### 3. 메모봇: 알려 줄 것과 거절할 것을 구분
- **문제:** 배경지식은 도와주되, AI가 글을 대신 써 주면 안 됩니다.
- **판단:** 질문 거르기 → 근거 찾기 → 근거 안에서 답하기의 세 단계로 나눴습니다.
- **결과:** 답해야 할 질문 65개를 하나도 막지 않았고, 사실 확인 답변 정확도는 **87%**(47/54)입니다.

> 실험 과정과 한계, 다음 계획은 [프로젝트 페이지](https://hayoung-create.github.io/Joseon_Essay_Contest/)에 정리했습니다.

<img src="images/readme/divider.svg" width="100%" alt=""/>

## 四. 문방사우 ― 사용 기술

| 분야 | 기술 |
|---|---|
| **LLM** | A.X 4.0 Light(7B) · PyTorch · QLoRA(PEFT) · NF4 양자화 · MCP |
| **OCR** | KoHandOCR · PaddleOCR |
| **서버** | Python · FastAPI |
| **앱** | React · TypeScript |

## 五. 방목(榜目) ― 팀과 협업 기록

2인 팀 **과거보러가조**의 프로젝트입니다. 기능별로 나눠, 각자 모델부터 앱 화면까지 맡았습니다.

- **박하영:** 문제생성 LLM, 손글씨 OCR, 메모봇, AI API 서버와 앱 연결, 논제 데이터, 인트로와 화면
- **이현경:** 평가 LLM, 훈장님 에이전트와 수업, 훈장님 서버, 모델 서빙과 배포, 앱 뼈대와 로그인

이 저장소는 박하영의 포트폴리오 페이지이며, 전체 코드와 협업 이력은 팀 저장소에 있습니다.

- [내 커밋](https://github.com/gonggong77/josunEssayContest/commits?author=hayoung-create)
- [내 PR](https://github.com/gonggong77/josunEssayContest/pulls?q=is%3Apr+author%3Ahayoung-create)
- [팀 저장소 전체 코드](https://github.com/gonggong77/josunEssayContest)

<img src="images/readme/divider.svg" width="100%" alt=""/>

<div align="center">
<sub>🌸 움직이는 그림은 팀 저장소 README의 디자인을 바탕으로 이 페이지에 맞게 고쳤습니다.<br/><b>조선논술대전</b> · 박하영</sub>
</div>
