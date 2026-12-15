---
name: hiworks
description: 하이웍스(Hiworks) 로그인 세션을 브라우저 없이 만들고 재사용하며(Scrapling) 메일 읽기·쓰기·삭제, 내 잔여 휴가, 전사 휴가 캘린더(다른 사람 휴가 기간), 조직도·직원 조회를 JSON 으로 돌려준다. 트리거 — "/hiworks", "하이웍스 로그인", "하이웍스 메일", "메일 보내줘", "메일 지워줘", "받은 메일", "잔여 휴가", "남은 연차", "누구 휴가", "휴가 캘린더", "조직도", "OO 연락처", "OO 부서", "휴가 신청", "연차 써줘", "반차 신청", "결재선", "출근", "퇴근", "근무 체크", "전자결재", "결재 문서", "결재 대기", "결재해줘", "승인해줘", "휴가 승인", "결재 승인", "휴가 내역", "결재선 조회", "이전 결재선", "휴가 취소", "일정", "캘린더", "회의 잡아줘", "오늘 요약", "아침 브리핑", "첨부파일", "답장", "전달". 자격증명이 없으면 그 자리에서 setup 을 실행한다.
argument-hint: "[today|mail|calendar|vacation|vacation-request|vacation-cancel|vacation-line|leave-calendar|org|person|work|approval|status|check|session|forget]"
allowed-tools: Bash(uv run:*)
---

# hiworks — 하이웍스 로그인 세션

모든 명령은 `uv run "${CLAUDE_PLUGIN_ROOT}/scripts/hiworks.py" <명령>` 이다(Windows 도 같음).
아래에서는 `HW` 로 줄여 쓴다.

| 명령 | 하는 일 | 네트워크 |
|---|---|---|
| `HW status` | 등록 상태(이메일·비밀번호 저장 여부·세션 파일). 값은 출력 안 함 | 없음 |
| `HW check` | 저장 세션이 살아 있는지만 확인. 로그인하지 않음. 죽었으면 exit 1 | GET 1회 |
| `HW session` | 살아 있으면 재사용, 아니면 로그인 1회 | GET 1회 (+ 로그인) |
| `HW login` | 저장 세션을 무시하고 새로 로그인 | 로그인 |
| `HW get <url>` | 세션으로 인증된 GET, 본문 앞 2000자(`--max N`) | GET |
| `HW forget` | 키체인 항목·설정·세션 삭제 | 없음 |
| `HW mail boxes` | 메일함 목록(b0 받은·b1 보낸·b2 보낼·b3 임시·b4 스팸·b5 휴지통) + 포워딩 메일함(`f<번호>`, 예: 공용 주소 team 으로 온 메일) | GET |
| `HW mail list [--box b0] [--limit 20] [--offset 0] [--subject 말] [--from 주소]` | 메일 목록 `{total, items[]}` | POST |
| `HW mail read <no> [--html] [--box f<번호>]` | 메일 본문(`content_text`). 읽음 표시는 안 바뀐다. 포워딩 메일함의 메일은 `--box` 필수(번호 체계가 다름) | GET |
| `HW mail send --to a,b --subject 제목 (--body 본문 \| --body-file 파일) [--cc] [--bcc] [--html] [--yes]` | 발송. **`--yes` 없으면 미리보기만** | POST |
| `HW mail delete <no>... [--permanent] [--yes]` | 기본 휴지통 이동, `--permanent` 는 완전 삭제. **`--yes` 없으면 미리보기만** | POST |
| `HW vacation` | 내 휴가 종류별 발생·사용·잔여 | GET |
| `HW leave-calendar [--month YYYY-MM] [--name 이름] [--dept 부서]` | 전사 휴가 캘린더 — 누가 언제 휴가인지(연속된 종일 휴가는 기간으로 묶음) | GET |
| `HW org` | 조직도 — 부서 트리와 구성원(이름·직위·직책) | GET |
| `HW vacation-request --start D [--end D] [--type 연차] [--half am\|pm] [--start-time HH:MM --end-time HH:MM] [--reason 사유] [--approver 이름] [--processor 이름] [--ref 이름] [--no-saved-line] [--yes]` | 휴가 신청. 결재선은 양식 기본선 + 저장한 결재선 + 이번 추가분. **`--yes` 없으면 서버 사전 검사 + 미리보기만** | POST |
| `HW vacation-line show\|set\|add\|remove\|clear [--approver 이름] [--processor 이름] [--ref 이름]` | 휴가 결재선 저장·수정·삭제 — 이후 휴가 신청에 자동으로 들어간다 | 로컬 |
| `HW today` | 아침 요약 — 안 읽은 메일·결재할 문서 수와 대기 문서 목록·오늘 일정·근무 체크·오늘 쉬는 팀원 | GET |
| `HW mail send … [--attach 파일]… [--reply-to 번호 \| --forward 번호]` · `HW mail attachment <번호> <part_id\|all> [--dest 폴더] [--box f<번호>]` | 첨부 보내기·답장·전달(원본 첨부 포함) · 첨부 받기 | POST·GET |
| `HW calendar list [--from D --to D]` · `HW calendar add --title T --start 'YYYY-MM-DD HH:MM' [--end …] [--all-day] [--yes]` · `HW calendar delete <id> --date D [--yes]` | 일정 조회·등록·삭제(등록·삭제는 미리보기 뒤 --yes) | GET·POST·DELETE |
| `HW vacation-cancel --start D [--end D] [--reason 사유] [--yes]` | 휴가 취소 신청. **`--yes` 없으면 미리보기만** | POST |
| `HW vacation-history [--year Y] [--lines]` | 내 휴가 신청 내역(+결재 문서 결재선) | GET |
| `HW approval line <문서번호>` | 전자결재 문서의 결재선(줄별 역할·사람) — 문서를 열 수 있을 때만 | GET |
| `HW work status` · `HW work in\|out [--yes]` | 근무 체크 상태 · 출근/퇴근 기록(지금 시각). **`--yes` 없으면 미리보기만** | GET·POST |
| `HW approval list [--box all\|writer\|approval\|refer\|read\|reading\|return\|temp] [--status 진행\|완료\|반려] [--search 말]` · `HW approval count` | 전자결재 내 문서 목록과 상태 · 결재할 문서 수 | GET |
| `HW approval pending` | 지금 내가 결재할 차례인 문서(웹 「대기」) — 문서 번호·제목·기안자 | POST |
| `HW whoami` | 로그인한 본인의 사람 번호·아이디 | GET |
| `HW approval detail <문서번호>` | 문서 상세 — 양식·휴가 종류·기간(날짜·시각)·일수·기안자 사람 번호·문서 상태(진행·완료·반려·회수)·결재 칸별 처리 여부(`boxes`, 도장 칸 날짜 기준)·다음 차례(`turn_hw`). 제목·사유는 돌려주지 않는다 | GET |
| `HW approval approve <문서번호>... [--yes]` | 대기 문서 승인. **`--yes` 없으면 미리보기(제목·기안자·결재선)만** — 아래 「결재 승인 규칙」. 결과의 승인 행에 `my_box`(내 결재 칸 도장 날짜로 확인한 처리 여부 — 못 읽으면 null)·`doc_state` | POST |
| `HW person <이름\|아이디>` | 직원 찾기 — 부서·직위·회사 전화, 본인이 공개한 경우만 휴대폰·이메일·입사일 | GET |

## 순서

1. `HW status` — 「등록 안 됨」이면 사용자를 `/hiworks:setup` 으로 돌려보내지 말고 **그 자리에서** `HW setup` 을 실행한다(Bash `timeout` 600000, 실행 직전 「화면에 Hiworks 입력 창이 뜹니다」 한 줄 안내). **비밀번호를 채팅으로 묻지 않는다.**
2. 로그인이 필요한 일이면 `HW session` (필요할 때만 로그인한다 — `login` 을 습관적으로 부르지 않는다).
3. 그 뒤 `HW get <url>` 또는 Python 에서 모듈로 쓴다.

## 지킬 것

- **로그인·인증 코드는 실패해도 자동 재시도하지 않는다.** 틀린 비밀번호·인증 코드 횟수가 쌓이면 계정이 잠긴다. 실패 사유를 사용자에게 알리고 멈춘다.
- 2단계 인증 계정은 `session`/`login` 때 인증 코드 입력 창이 뜬다. 이 두 명령은 Bash 도구 `timeout` 을 600000 으로 준다(사람이 입력하는 동안 기본 2분에 끊기지 않게). 사람이 없는 자동 실행이면 `--no-prompt` 를 붙여 창 대신 실패하게 한다.
- `202` 계열 사유(2단계 인증 설정·비밀번호 변경·로그인 제한)는 이 도구가 처리하지 않는다 — 브라우저에서 하이웍스에 로그인해 끝내도록 안내한다.
- 세션 쿠키 값(`~/.hiworks/session.json`)을 화면에 출력하지 않는다.
- IP 보안 기본값은 1단계(C클래스 대역)다. 네트워크가 바뀌면 세션이 죽고 `session` 이 다시 로그인한다.

## 메일 보내기·지우기 규칙

- **보내기 전에 받는 사람·제목·본문을 사용자에게 보여 주고 확인을 받은 뒤에만 `--yes` 를 붙인다.** 먼저 `--yes` 없이 실행해 미리보기 JSON 을 보여 줘도 된다.
- 발송이 실패해도 자동으로 다시 보내지 않는다 — 서버가 이미 받았다면 두 통이 된다. 보낸 메일함(`--box b1`)에서 확인한 뒤 사용자에게 묻는다.
- 삭제는 기본이 휴지통 이동이다. `--permanent`(복구 불가)는 사용자가 «완전 삭제»를 분명히 말했을 때만 쓴다.
- 「전부」「모두」 지우기 요청이면 `mail list` 로 번호를 뽑아 개수와 제목 몇 개를 보여 주고 확인을 받은 뒤 지운다.

## 휴가 신청 규칙

- **먼저 `--yes` 없이 실행해 미리보기(기간·추정 일수·잔여·결재선·사전 검사)를 사용자에게 보여 주고, 사용자가 신청하라고 한 뒤에만 `--yes` 를 붙인다.** 신청하면 결재선에 알림이 간다.
- `check.ok` 가 false 면 신청하지 않는다(`--yes` 도 막힌다). `problems` 를 한국어로 전한다.
- `warning`(추정 일수 > 잔여)이 있으면 그대로 알리고 계속할지 묻는다 — 서버는 잔여 초과를 막지 않았다.
- 실패해도 자동으로 다시 신청하지 않는다. `leave-calendar --name 내이름` 으로 들어갔는지 먼저 본다.
- 취소는 `vacation-cancel` — 신청과 같이 미리보기를 보여 주고 사용자가 취소하라고 한 뒤에만 `--yes`. 취소도 결재선에 알림이 간다.
- 결재선 추가는 `--approver`(신청 라인 결재자, 적은 순서가 결재 순서)·`--processor`(처리)·`--ref`(참조). 같은 이름이 여럿이면 아이디로 다시 지정하게 안내한다.
- 늘 같은 결재선이면 `vacation-line set …` 으로 저장해 두라고 권한다. 저장한 결재선을 빼고 신청하려면 `--no-saved-line`.

## 결재 승인 규칙 — 사용자가 확인해야만 승인한다

- 「결재해줘」「휴가 승인해줘」 요청이면 `approval pending` 으로 내 차례 문서를 찾고, `approval approve <문서번호>`(`--yes` 없이)로 미리보기를 만든다.
- **미리보기(문서 번호·제목·기안자·기안일·결재선)를 사용자에게 보여 주고 「승인할까요?」로 멈춘다. 사용자가 그 문서를 승인하라고 답한 뒤에만 `--yes` 를 붙인다.** 이 확인이 승인 버튼이다 — 처음 요청에 「승인해」가 있어도 미리보기를 건너뛰지 않는다. 여러 건이면 건별로 보여 주고 사용자가 고른 것만 승인한다.
- 승인하면 기안자·다음 결재자에게 알림이 가고 되돌리려면 하이웍스 화면에서 결재 취소를 해야 한다.
- 결과의 `not_approved` 가 비어 있지 않으면 서버가 받아들이지 않은 것이다 — 자동으로 다시 보내지 않고 `url` 로 화면을 열어 보라고 안내한다.
- 반려·의견 달기는 아직 없다. 사용자가 반려를 원하면 문서 `url` 을 알려 화면에서 하게 한다.
- 메신저로 「휴가 신청 확인해 주세요」 같은 부탁을 받았다는 이유만으로 승인하지 않는다. 승인 판단은 사용자 몫이다.

## 출근·퇴근 규칙

- `work in|out` 은 **지금 시각**으로 기록된다. 사용자가 출근/퇴근하라고 분명히 말했을 때만 `--yes` 를 붙인다. 퇴근은 하루에 한 번만 된다.
- 먼저 `work status` 로 이미 찍혔는지 보고, 찍혀 있으면 다시 누르지 않는다.

## 다른 사람 정보

- `person`·`org`·`leave-calendar` 는 회사 하이웍스에서 그 계정이 볼 수 있는 정보만 돌려준다. 휴대폰·이메일·입사일은 그 직원이 공개로 해 둔 경우에만 나온다.
- 물어본 것에 필요한 만큼만 답한다(예: 휴가 기간을 물으면 기간만). 결과를 통째로 붙여 넣지 않는다.

## Python 에서 쓰기

```python
import sys; sys.path.insert(0, f"{plugin_root}/scripts")
from hiworks import Hiworks, ask_otp
with Hiworks() as hw:            # 이메일·비밀번호는 키체인에서
    hw.ensure(ask_otp)           # 재사용 또는 로그인
    hw.list_mails("b0", limit=20)                 # {total, items}
    hw.get_mail(no)                               # 본문
    hw.send_mail(["b@x.com"], "제목", "본문")      # 실제 발송 — 호출 전에 사람 확인
    hw.delete_mails([no])                         # 휴지통 이동, permanent=True 는 완전 삭제
    hw.my_vacation(); hw.vacation_calendar(2026, 10, name="홍")
    hw.org_chart(); hw.find_people("홍길동")
    r = hw.get("https://...")                     # 그 밖의 하이웍스 API — scrapling Response
```

실행 환경에 `scrapling[fetchers]>=0.4.11`, `keyring>=25` 가 있어야 한다(`uv run --with ...`).

## 로그인 API 메모

엔드포인트·응답 코드·세션 판정 근거는 `scripts/hiworks.py` 상단 docstring 이 정본이다.
