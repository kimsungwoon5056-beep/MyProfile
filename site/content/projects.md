---
title: "프로젝트"
description: "2026학년도 2학기에 만든 프로젝트: 디톡스 PVP, SimCheong, 공모전 출품작, Hugo 포트폴리오 제작 기록"
draft: false
---

2026학년도 2학기에 직접 만들고 배포한 프로젝트입니다. 프로젝트마다 무엇을 만들었는지, 제가 맡은 일, 사용한 기술, 확인할 수 있는 주소를 정리했습니다. 커밋 수는 2026년 9월 1일부터 12월 9일까지 제 계정으로 작성한 커밋이며, 병합(merge) 커밋은 뺐습니다.

| 프로젝트 | 형태 | 내 역할 | 커밋 | 확인 주소 |
|---|---|---|---|---|
| 디톡스 PVP | 개인, 초급프로젝트 Term Project | 기획·개발·테스트·배포 전부 | 191 | [코드](https://github.com/kimsungwoon5056-beep/jbnu-term-project) |
| SimCheong | 4인 팀, 캡스톤 | 횡단보도 탐지, 신호 안내, 차량 추적·AR 개선 | 104 | [코드](https://github.com/KimKimParkLee/SimCheong) |
| 올리기 전에 | 개인, 과기부×엘리스 AI 챌린지 출품 | 기획·개발 | 19 | [코드](https://github.com/kimsungwoon5056-beep/olligi-jeone) · [시연](https://kimsungwoon5056-beep.github.io/olligi-jeone/) |
| 그날 그 무대 | 개인, 한국체육산업개발 공공데이터 활용 경진대회 출품 | 데이터 정리·웹 개발 | 2 | [코드](https://github.com/kimsungwoon5056-beep/olpark-archive) · [시연](https://kimsungwoon5056-beep.github.io/olpark-archive/) |
| 나르미와 달이의 조달 퀘스트 | 개인, 조달청 AI 게임·콘텐츠 공모전 출품 | 게임 기획·개발 | 7 | [코드](https://github.com/kimsungwoon5056-beep/pps-quest-d2t5g) · [시연](https://kimsungwoon5056-beep.github.io/pps-quest-d2t5g/) |
| Hugo 포트폴리오 제작과 배포 | 개인, 초급프로젝트 수업 과제 | 이 사이트 | - | [코드](https://github.com/kimsungwoon5056-beep/MyProfile) |

## 디톡스 PVP

**폰을 내려놓은 사람이 이긴다.** 스마트폰 사용 기록이 나를 닮은 도트 캐릭터에 스며들고, 그 캐릭터로 최대 4명이 실시간 대결하는 웹 서비스입니다.

- **기간과 형태:** 2026년 11~12월, 개인(1인 개발), 초급프로젝트 Term Project
- **확인 주소:** 코드 [jbnu-term-project](https://github.com/kimsungwoon5056-beep/jbnu-term-project), 배포 주소 `s.jedutools.io:21059`(학교 JCloud 서버, 브라우저 주소창에 `http://`와 함께 입력)

| 홈(캐릭터·디지털 건강) | 오늘 기록 | 대결(1인칭) |
|---|---|---|
| ![홈 화면: 앱이 스며든 도트 캐릭터와 디지털 건강](../images/projects/detox-home.png) | ![오늘 기록 화면: 스크린 타임과 걸음 수 입력](../images/projects/detox-record.jpg) | ![대결 화면: 1인칭 근접전](../images/projects/detox-battle.png) |

### 주요 기능

- 이메일 회원가입·로그인, 나를 닮은 모습(피부색·머리·안경) 만들기
- 하루 스마트폰 사용과 걸음 수 기록(등록·조회·수정·삭제), 스크린 타임 캡처를 브라우저 안에서 글자 인식으로 읽어 채우기
- 많이 쓴 앱이 캐릭터의 머리·옷·손에 스며들고, 사용량에 따라 얼굴·눈·자세·배경과 디지털 건강(%)이 바뀜
- 오늘의 캐릭터로 최대 4명 실시간 대결: 직접 만든 광선 투사 1인칭 화면, 모드 12가지, 무기 11종, 막기·패링, 연습 봇

### 내 역할

혼자 만든 프로젝트라 모든 단계를 직접 했습니다.

- **기획:** 디지털 건강 계산식, 앱이 캐릭터에 스며드는 규칙, 사용 습관이 대결 능력이 되는 규칙
- **데이터와 보안:** Firestore·Realtime Database 구조를 설계하고 Security Rules를 작성했습니다. 화면을 거치지 않은 요청도 막히는지 에뮬레이터 규칙 시험 59개로 확인합니다.
- **품질:** Vitest 테스트 634개, GitHub Actions(린트·테스트·빌드·규칙 검사), 다섯 차례 점검과 수정
- **배포:** JCloud(Ubuntu + Nginx) 서버를 준비하고 배포 스크립트를 만들었습니다.
- **작업 방식:** 작업은 Issue로 등록한 뒤 브랜치에서 진행했고, Actions 검사를 통과한 Pull Request만 병합했습니다.

### 사용 기술

React 19, Vite, Firebase(Authentication, Cloud Firestore, Realtime Database), Vitest, Testing Library, GitHub Actions, JCloud(Nginx). 디자인 패턴 10가지(Strategy, Adapter, Template Method, State, Command, Factory Method, Observer, Facade, Object Pool, Repository)를 실제 동작하는 코드에 적용하고 협력 테스트로 확인했습니다.

![구성도: 브라우저의 화면·처리 규칙·데이터 접근 세 층과 JCloud·Firebase](../images/projects/detox-architecture.png)

### 해결한 문제 사례

- **보안 규칙 빈틈:** 대결 중에 자기 상태를 지웠다가 다시 쓰면 체력·목숨 상한 검사를 건너뛸 수 있었습니다. 거절을 기대하는 시험을 먼저 올려 CI가 실패하는 것을 확인한 뒤 규칙을 고쳤습니다([Issue #139](https://github.com/kimsungwoon5056-beep/jbnu-term-project/issues/139), [PR #140](https://github.com/kimsungwoon5056-beep/jbnu-term-project/pull/140)).
- **화면마다 다른 순위:** 지연과 끊김이 있으면 온라인 대결에서 화면마다 순위가 달라질 수 있었습니다. 늦게 받은 공격을 앞당기는 처리와 끊김 판정을 고친 뒤, 무작위 지연을 흉내 낸 온라인 44판에서 모든 화면의 순위가 같은지 자동 실험으로 확인합니다([Issue #91](https://github.com/kimsungwoon5056-beep/jbnu-term-project/issues/91), [#93](https://github.com/kimsungwoon5056-beep/jbnu-term-project/issues/93), [#109](https://github.com/kimsungwoon5056-beep/jbnu-term-project/issues/109)).

### 실행 방법

Node.js 24 이상에서 `npm ci` → `npm run dev`로 실행합니다. Firebase 설정값은 저장소의 `.env.example`을 `.env.local`로 복사해 채웁니다. 자세한 내용은 [README](https://github.com/kimsungwoon5056-beep/jbnu-term-project#readme)에 있습니다.

## SimCheong (심청)

라이다 없이 일반 스마트폰 카메라와 GPS만으로 시각장애인의 보행 중 장애물과 횡단보도를 알려 주는 앱입니다. 이전 학기 프로젝트를 인계받아 4인 팀 캡스톤으로 이어 가고 있습니다.

- **기간과 형태:** 2026년 9월~, 4인 팀 캡스톤
- **확인 주소:** 팀 저장소 [KimKimParkLee/SimCheong](https://github.com/KimKimParkLee/SimCheong), [내 커밋 목록](https://github.com/KimKimParkLee/SimCheong/commits/main/?author=kimsungwoon5056-beep)
- **사용 기술:** Unity 6, AR Foundation, Sentis·LiteRT(기기 안 물체 인식), ArcGIS 3D 지형, OpenStreetMap

### 내가 맡은 일

10월 기록에는 담당 범위를 정하는 중이라고 적었는데, 그 뒤 실제로 맡아 한 일은 다음과 같습니다(9월 이후 본인 커밋 104개).

- **횡단보도 탐지:** 학습 데이터를 합쳐 모델을 학습시키고, 한국 거리 평가 세트와 잘못 잡은 사진으로 기준값별 성능을 평가한 뒤 앱에 연결했습니다. 지도 50m 안에 횡단보도가 없으면 모델을 덜 자주 돌려 발열과 속도를 아꼈습니다.
- **신호 안내:** 실시간 신호 API를 앱에서 부르고, 측정한 신호 주기로 횡단보도 안내에 신호를 붙이는 가상 신호등과 "초록불로 바뀜" 알림을 만들었습니다.
- **오류 수정:** 서울 신호의 남은 시간 값 `36001`(모름)을 36초로 읽던 문제를 지자체별 단위로 읽도록 고쳤고, 같은 차가 두 대로 보이던 추적 오류와 3D 모형이 중간부터 안 보이던 오류를 고쳤습니다.
- **AR과 성능:** AR 바닥 평면을 카메라와 수평 3m 안의 발밑 평면으로 고르게 했고, 느린 프레임에서도 물체 탐지가 멈추지 않게 했습니다. 기기 온도와 추론 간격을 측정하는 실험 스위치를 만들어 결과를 기록했습니다.
- **협업:** 작업마다 이슈 번호(A-14~A-36)를 붙여 커밋하고, 팀원 리뷰를 반영했습니다.

## 올리기 전에

사진을 SNS에 올리기 전에, 사진 속 개인정보(이름, 전화번호, 주소, 카드 번호, 위치 정보 등)를 **브라우저 안에서** 찾아 설명하고 가려 주는 서비스입니다. 사진은 서버로 보내지 않습니다.

- **형태:** 개인, 2026 과기부×엘리스 AI 챌린지 출품(기획안 + PoC)
- **내 역할:** 기획, 개인정보 판단 규칙, 장면 판단 모델 연결, 올릴 곳별 위험 설명, 오프라인 앱
- **사용 기술:** JavaScript, 브라우저 안에서 도는 AI 모델, Service Worker
- **확인 주소:** [코드](https://github.com/kimsungwoon5056-beep/olligi-jeone) · [시연](https://kimsungwoon5056-beep.github.io/olligi-jeone/)

## 그날 그 무대

2010년부터 올림픽공원 무대에 오른 공연과 가수들의 친필 사인 포스터를 **날짜와 가수 이름으로 찾아보는 기록관**입니다.

- **형태:** 개인, 2026년도 한국체육산업개발 공공데이터 활용 경진대회 출품
- **내 역할:** 공공데이터 정리와 연결, 날짜·가수 검색, 공연 연표, 사인 포스터 전시관, 해마다·공연장마다 그래프
- **사용 기술:** Python(데이터 정리), HTML·CSS·JavaScript, GitHub Pages
- **확인 주소:** [코드](https://github.com/kimsungwoon5056-beep/olpark-archive) · [시연](https://kimsungwoon5056-beep.github.io/olpark-archive/)

## 나르미와 달이의 조달 퀘스트

나르미와 달이가 발명가의 산불 감시 드론을 소방서에 전하기까지, 조달의 다섯 단계(혁신제품 발굴, 나라장터 공정 입찰, 비축, 품질 검사, 납품)를 날고 내려서 직접 해 보는 3D 비행 어드벤처입니다. 설치 없이 브라우저에서 바로 실행됩니다.

- **형태:** 개인, 2026 조달청 AI 게임·콘텐츠 공모전(AI게임 부문) 출품
- **내 역할:** 게임 기획과 개발, 시연 영상 제작
- **사용 기술:** HTML·CSS·JavaScript, GitHub Pages
- **확인 주소:** [코드](https://github.com/kimsungwoon5056-beep/pps-quest-d2t5g) · [시연](https://kimsungwoon5056-beep.github.io/pps-quest-d2t5g/)

## 수업 활동 기록: Hugo 포트폴리오 제작과 배포

아래는 2026년 10월 15~16일 초급프로젝트 수업 과제로 이 사이트를 만들 때 남긴 기록입니다. 당시 내용을 그대로 둡니다.

- **활동 기간:** 2026년 10월 15일부터 진행 중
- **활동 형태:** 개인 수업 과제
- **현재 상태:** 공개 배포 완료, 콘텐츠와 검증 기록 보완 중

#### 활동 목적

초급프로젝트 과제에서 자기소개와 실제 학습 과정을 보여주는 개인 사이트를 만들고, GitHub에 변경을 올리면 공개 사이트에 자동으로 반영되는 배포 흐름을 구성하는 것이 목표입니다. 사이트가 열리는 것뿐 아니라 메뉴 이동과 작은 화면에서의 사용도 확인하고 있습니다.

#### 본인 역할과 AI 지원 범위

개인 과제로 Hugo Coder 테마를 다운로드하고 제공된 준비 스크립트에 MyProfile 저장소 주소를 입력했습니다. Git Bash에서 초기 업로드와 이름·소개·GitHub 링크 변경을 커밋하고 push했습니다. 이후 소개 내용과 대표 활동 방향을 정하고 AI에 문안·설정·코드 보완을 요청했습니다.

대표 활동은 진행 중인 캡스톤 대신 이 포트폴리오 제작·배포로 정했습니다. 캡스톤은 아직 진행 초기라 개인 구현·검증 결과가 없어서, 완료 성과처럼 쓰기보다 실제로 수행하고 확인할 수 있는 활동을 대표로 삼았습니다. 작업 중에는 화면 아래쪽에 크게 떠 있던 화면 모드 버튼을 받아들이지 않고 제거를 요청했고, 대신 설정 메뉴 안에서 고르도록 제안했습니다. 배포가 막혔을 때는 Actions에서 직접 재실행과 수동 실행을 했습니다.

한국어 콘텐츠 정리, 모바일 메뉴와 접근성 코드, 경로 수정, README 작성 및 일부 커밋·배포 확인에는 Codex(10월 15~16일)의 도움을, 예시 콘텐츠 정리·푸터 개선·배포 실패 기록·검증 기록에는 Claude Code(10월 16일)의 도움을 받았습니다. 초기 직접 수행한 작업과 AI가 도구로 수행한 수정·검사는 구분합니다. AI 검사 결과를 본인의 직접 검사 결과로 표시하지 않습니다.

#### 사용 기술과 실제 적용

- **Hugo와 Markdown:** 소개·프로젝트·학습 기록을 페이지로 만들고 정적 HTML을 생성했습니다.
- **Git과 GitHub:** 실제 수정 내용을 커밋으로 남기고 main 브랜치에 push했습니다.
- **GitHub Actions와 Pages:** main push를 받아 빌드한 사이트를 공개 HTTPS 주소에 배포했습니다.
- **HTML과 CSS:** AI 지원으로 메뉴·본문 링크 표시·키보드 초점·배포 경로를 수정했습니다. 화면 모드 전환 버튼은 사용 후 불편하여 제거했습니다. 코드와 결과를 읽고 검증하는 학습을 이어가고 있습니다.

#### 수행 과정과 방법의 선택 이유

1. Hugo Coder 테마와 수업 제공 스크립트로 초기 사이트를 준비했습니다. 테마 선택 당시의 자세한 개인 판단은 별도로 기록하지 않았습니다. 현재는 텍스트 중심의 소개와 학습 기록을 구성할 수 있어 이 구조를 유지하고 있습니다.
2. Git Bash에서 업로드한 뒤 Actions와 공개 주소를 확인했습니다. 준비 스크립트 실행과 원격 업로드는 서로 다른 단계였습니다.
3. 예시 인물·메뉴를 본인 정보와 한국어 콘텐츠로 바꾸었습니다.
4. 모바일 메뉴는 작은 화면에서도 메뉴 항목을 바로 찾고 키보드로 접근하도록 접지 않고 항상 보이는 방식으로 보완했습니다. 이는 AI가 제안·구현한 개선이며 실제 동작 검사 범위를 함께 기록했습니다.
5. 글꼴·아이콘 경로와 불필요한 파일 참조를 수정한 후 빌드와 공개 배포를 다시 확인했습니다.
6. 화면 모드 버튼은 화면을 가려 제거하고, 상단 **설정** 메뉴(소개·프로젝트·학습 기록에 이은 네 번째 메뉴) 안에서 밝게·어둡게·기기 설정을 고르도록 바꾸었습니다. 아이콘과 문구가 거슬린다는 사용 경험에 따라, 늘 떠 있는 버튼 대신 필요할 때 찾아 쓰는 메뉴 방식을 택했습니다.
7. 배포 단계가 실패했을 때 Actions 로그의 오류 문장으로 원인을 좁히고, 재실행·수동 실행 뒤 다음 push의 자동 배포까지 확인했습니다. 자세한 과정은 [배포 실패와 복구 기록](../posts/deploy-failure-recovery/)에 있습니다.
8. 테마 예시 글과 빈 분류 페이지를 정리하고, 공개 화면 아래쪽에 맨 위로 링크와 실제 배포된 커밋(배포 버전)을 표시해 보고서의 버전과 공개 화면을 대조할 수 있게 했습니다.

#### 실제 산출물과 중간 결과

- [공개 홈페이지](https://kimsungwoon5056-beep.github.io/MyProfile/): 본인 소개·프로젝트·학습 기록을 제공합니다.
- [소스와 변경 이력](https://github.com/kimsungwoon5056-beep/MyProfile): 설정·본문·템플릿과 수정 과정을 확인할 수 있습니다.
- [직접 커밋한 이름과 소개 수정](https://github.com/kimsungwoon5056-beep/MyProfile/commit/8816b84): 첫 배포 후 이름·소개·GitHub 링크를 변경했습니다.
- [설치와 재배포 안내](https://github.com/kimsungwoon5056-beep/MyProfile/blob/main/README.md): 필요한 도구와 수정 파일 위치를 정리했습니다.
- [AI 수행 검증 기록](https://github.com/kimsungwoon5056-beep/MyProfile/blob/main/verification/2026-10-16.md): 검사 결과와 미확인 범위를 구분했습니다.
- [자동 배포 실행 이력](https://github.com/kimsungwoon5056-beep/MyProfile/actions): main push 이후 빌드·배포 결과를 확인할 수 있습니다.
- [배포 실패와 복구 기록](../posts/deploy-failure-recovery/): 배포 단계 시간 초과와 진행 중 배포 오류를 로그로 확인하고, 다시 배포해 push 자동 배포까지 재확인한 과정입니다.
- [1440px·390px 결과 화면](https://github.com/kimsungwoon5056-beep/MyProfile/tree/main/verification/screenshots): Edge 기기 모드로 캡처한 이 페이지의 데스크톱·모바일 화면입니다(AI 캡처).

#### 배운 점과 다음 개선

준비 스크립트가 Git 업로드까지 대신하지 않으며, push 뒤에도 Actions와 실제 화면을 확인해야 한다는 점을 배웠습니다. git diff로 수정 내용을 비교하고 보기 화면에서 q로 나오는 방법도 익혔습니다.

직접 확인한 결과는 다음과 같습니다.

- Chrome 200% 확대에서 메뉴와 글을 읽고 사용할 수 있었습니다. 화면 모드 아이콘과 문구가 거슬린다는 의견을 전달해 AI 지원으로 버튼을 제거했습니다.
- Edge에서 마우스 없이 Tab으로 소개·프로젝트·학습 기록 메뉴를 선택하고 Enter로 이동했을 때 선택 테두리가 보였고 세 메뉴 모두 열렸습니다.
- 화면 모드를 다시 고를 수 있도록 상단 **설정** 메뉴 안으로 옮기자고 제안했고, 어둡게 선택 후 다른 페이지 이동·새로고침에도 유지되고 밝게로 되돌아오는 것을 확인했습니다.
- 10월 16일 오전 3시 7분, Edge 개발자 도구의 기기 툴바에서 화면 너비를 1440 → 768 → 390 → 1440px로 새로고침 없이 바꾸는 동안 상단 메뉴가 숨지 않고 계속 보이는 것을 확인했습니다.
- 이 페이지의 산출물 링크를 모두 눌러 열리는 것과, 본인 역할과 AI 지원 범위 설명이 실제 작업과 맞는 것을 확인했습니다.

배포 실패를 겪으면서 Actions 작업이 끝난 것과 GitHub Pages 배포가 정리된 것은 다른 상태이고, 같은 오류에서 재실행만 반복해서는 해결되지 않는다는 것을 배웠습니다.

현재 한계는 AI가 수행한 검사 중 본인이 직접 재현하지 않은 항목(다른 브라우저, 캐시를 끈 접속 등)이 남아 있다는 점입니다. 다음에는 이 항목을 직접 확인하고, 캡스톤에서 실제 Android 실행 검증을 시작하면 같은 방식으로 과정과 결과를 기록하겠습니다.
