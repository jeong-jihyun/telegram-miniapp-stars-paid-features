# 설계 요약
별단어(STAR WORDS) — 하루 열 단어, 더 원하면 별로. 텔레그램 안에서 바로 여는 단어 퀴즈 미니앱과 봇의 설계. 누구나 하루 10단어 퀴즈를 무료로 풀고, 더 깊은 주제 단어장(여행·비즈니스 이메일 등)은 텔레그램 Stars로 한 번 사서 계속 쓰며, 무제한 복습과 매일 알림은 Stars 월 구독으로 연다. 디지털 상품이라 결제는 텔레그램 Stars로만 받고, 카드 정보는 앱이 전혀 보지 않는다. 사용자 정보는 텔레그램 사용자 ID와 학습 기록만 남긴다. 봇과 미니앱은 Cloudflare Workers 무료 티어에서 돌린다. Stars를 실제 돈으로 바꾸는 조건(출금 대기 기간·최소 수량)과 수수료는 출시 전에 텔레그램 문서에서 확인한다. 모바일 서비스.

## 저장소 원래 내용 (보존)
- 원래 docs/README.md: [PRJ-0321] 텔레그램 미니앱·봇 유료 기능(Stars 결제) 판매
- 원래 설명: 텔레그램 봇/미니앱에 프리미엄 기능을 붙이고 텔레그램 Stars로 디지털 상품·구독을 판매. 근거(추정): 텔레그램이 Stars를 디지털 상품 결제 수단으로 공식 제공 중이라 별도 결제사 계약 없이 판매 가능, 실제 수익 규모는 확인 못함. 무자본 이유: 봇 생성 무료, Cloudflare Workers 무료 티어로 호스팅. 출처: https://core.telegram.org/api/stars , https://www.theblock.co/post/298954/telegram-launches-digital-mini-app-payment-system-telegram-stars 설계 문서: https://docs.google.com/document/d/1DoIB7fhQx0KUQLHib1fVm-pGIkBpkRI8MOJcI-JqOHA/edit

## 모바일 서비스 설계 (docs 산출물, 첫 구현 기준)
- 코드가 아직 없어 app/core.js 엔진부터 새로 만든다.
- 디자인: 주요색 #22436E + 강조색 #FFE1A8, Pretendard, 카드 18px, 하단 탭 5개(오늘 / 단어장 / 퀴즈 / 상점 / 내 정보).
- 자세한 내용: UI·기능정의서·API·디자인시스템 docx 4종, 모바일 프로토타입 html, 디자인 이미지 3장.
