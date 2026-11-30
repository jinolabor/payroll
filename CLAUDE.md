# 급여 대행 프로그램 저장소 — 작업 규칙

이 저장소의 `index.html` 은 GitHub Pages(https://jinolabor.github.io/payroll/)로 TEAM JINO 구성원에게 바로 배포된다.

## 반드시 지킬 것

1. **`index.html` 은 항상 "로그인 포장본"이어야 한다.**
   포장본 = TEAM JINO 비밀번호 화면 + 암호화된 프로그램 본문(`PAYLOAD`). 열쇠 파일(`config-files/key.json`)을 확인한 뒤 본문을 푼다.
   잠금 없는 프로그램 원본(`window.ACCESS_GATE` 가 그대로 보이는 5,000여 줄 파일)을 `index.html` 로 올리면 안 된다.
2. **올리기(commit·push) 전에 반드시 검사한다.**
   ```
   bash tools/check-wrapped.sh index.html
   ```
   "확인: 로그인 포장본입니다." 가 나오지 않으면 올리지 않는다.
3. **프로그램을 고쳤으면 원본을 다시 포장한 뒤 올린다.** 포장에는 공용 열쇠가 필요하다. 열쇠가 없어 포장할 수 없으면 올리지 말고 사용자에게 알린다. 원본을 임시로라도 올리지 않는다.
4. 포장본은 변경 시 보통 `index.html` 한 줄(`PAYLOAD`)만 바뀐다. 수천 줄이 바뀌는 diff 가 나오면 원본을 올리려는 것이니 멈춘다.

## 왜 중요한가

- 원본이 올라가면 누구나 로그인 없이 프로그램 화면을 열 수 있다.
- 구성원 PC 의 급여 자료는 로그인 때 만들어지는 공용 열쇠로 잠겨 있어, 원본으로는 어떤 비밀번호로도 열리지 않는다("비밀번호가 맞지 않습니다"). 2026-11-21 에 실제로 발생했다.

## 안전장치

`.github/workflows/guard-login.yml` 이 올라온 `index.html` 을 검사해, 포장본이 아니면 직전 포장본으로 자동 복구한다. 이 장치를 끄거나 우회하지 않는다.

## 공용 로그인 (TEAM JINO 첫 화면과 함께)

로그인 포장본의 로그인 화면 스크립트에 `const PK='jinoPortal'` 부분(jpGet·jpSet·jpOff)과 「공용 로그인이 있으면 비밀번호 없이 엶」 부분이 있다. 한 곳(첫 화면 https://jinolabor.github.io/ 또는 다른 TEAM JINO 프로그램)에서 로그인하면 12시간 동안 비밀번호 없이 열린다. 포장본을 다시 만들 때 이 부분을 지우지 않는다. 열쇠 파일에 내 줄이 없으면 `jpOff()` 로 지운다(퇴사자 차단).

## 용어

사무소 구성원은 '직원'이 아니라 'TEAM JINO'(구성원)로 쓴다.

## 저장소 위치

2026-11-24 dhkim0629-ops/jino-payroll 에서 이 저장소(jinolabor/payroll)로 옮겼다. 앞으로는 이 저장소에만 올린다. 예전 저장소는 구성원 PC 자료 확인 뒤 안내 화면으로 바뀐다.

## 왼쪽 이동 막대

로그인 포장본의 로더 스크립트에 풀린 본문 끝에 `<script src="/jino-nav.js">` 를 넣는 부분이 있다(TEAM JINO 다른 프로그램으로 가는 왼쪽 막대, 파일은 jinolabor/jinolabor.github.io 의 `jino-nav.js`). 포장본을 다시 만들 때 지우지 않는다(넣는 코드: 근로계약서 원본 저장소 `tools/sso.py` 의 `nav(html)`).
