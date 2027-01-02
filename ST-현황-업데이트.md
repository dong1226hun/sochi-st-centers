# ST 현황 · 통계 탭 업데이트 방법

`st-status.html`의 숫자를 새로 고칠 때 읽는 문서. 화면 모양은 `CLAUDE.md`를 따른다.

통계 탭에는 따로 적어 둔 숫자가 없다. 페이지를 열 때마다 파일 안의 데이터로 다시 계산한다.
그래서 "통계 업데이트"는 **데이터를 최신으로 고치는 일**이다. 통계 숫자를 코드나 화면에 직접 적지 않는다.

## 사용자에게서 받는 것

| 무엇 | 사용자가 하는 말 | Claude가 하는 일 |
|---|---|---|
| 우리 조(5조) 기록 | 누가 · 무엇(Sealant · RF · PRR · 발치 · 불소) · 몇 건 · 완료인지 리퍼인지 · 환자 메모 | `CASES` · `MEMOS`에 그대로 적는다 |
| 다른 조 기록 | "다른 조 업데이트" (기준 날짜를 말해 주면 그 날짜까지) | 12/31까지는 레포팅 엑셀 값을 그대로 두고, 1/1 이후만 드라이브 체어배정표에서 센다 |
| 케이스레포팅 엑셀 | 새 엑셀 파일 | 소치 시트 "진행 완료" 값으로 `OTHERS`를 통째로 바꾼다 |
| 조원 · 기준이 바뀜 | 바뀐 내용 | `GROUPS` · `MEMBERS` · `RULE` · `HALF`를 고친다 |

우리 조는 체어배정표에서 세지 않는다. 사용자가 알려 준 것만 적는다.

## 데이터가 통계에 들어가는 방식

| 데이터 | 내용 | 통계에서 |
|---|---|---|
| `MEMBERS` | 우리 조 8명 | 첫 사람의 조가 "우리 조"(강조 표시)가 된다 |
| `CASES` | 우리 조 치료 기록 한 줄씩 | `status:"완료"`만 센다. 리퍼는 통계에 안 들어간다(사람 카드 막대에만) |
| `OTHERS` | 다른 조 사람별 건수 | PRR은 한 건씩 Sealant · RF 중 적은 쪽에 넣은 뒤 센다(`splitPRR`) |
| `OTHERS_NEXT` | 다른 조의 내일 이후 술식 | 통계에 안 들어간다(다른 조 카드의 "1학기 완료 예정"에만) |
| `GROUPS` | 조 명단 | 조별 평균 · 순위 범위를 이 명단으로 나눈다 |
| `RULE` · `HALF` | 기준 건수 · 그 절반 | 평균 막대 칸 수, 그래프 가로 칸 수가 `RULE`을 따른다. 평균 · 조별 평균의 "1학기 완료 제외"는 `HALF`를 따른다 |

- 기록이 없는 사람도 0건으로 평균에 들어간다. 그러려면 `OTHERS`에 `"이름":{}`으로 있어야 한다.
- **조용히 빠지는 경우가 있다.** `GROUPS`에 있는데 `MEMBERS` · `OTHERS`에 없으면 오류 없이 통계에서 빠진다. 반대로 `OTHERS`에만 있으면 조별 평균에서 빠진다. 그래서 고칠 때마다 아래 점검 스크립트를 돌린다.
- 그래프에서 기준을 넘는 건수는 마지막 칸(Sealant+RF 8건, 발치 · 불소 2건)에 합쳐 센다. 평균은 넘친 건수까지 그대로 센다.
- 탭의 인원수(통계 58명 등)는 자동으로 센다.

## 1. 우리 조 업데이트

`CASES`에 한 줄을 더한다. 같은 날 같은 환자에게 같은 치료를 여러 건 했으면 `n`에 건수를 적는다.

```js
{"who":"장준범","type":"RF","n":2,"status":"완료","note":"pt.손휘윤"},
```

- `type`은 `"Sealant"` · `"RF"` · `"발치"` · `"불소"` 넷 중 하나. FS · Seal은 Sealant.
- PRR은 한 건씩 그 사람의 Sealant · RF 중 적은 쪽에 넣고(같으면 Sealant) `note`에 `"PRR"`을 적는다. PRR 2건이면 보통 Sealant 1 + RF 1.
- 리퍼를 치료하면 그 줄의 `status`를 `"완료"`로 바꾼다. 일부만 했으면 줄을 둘로 나눈다(리퍼 `n:3` 중 2건 완료 → 완료 `n:2` + 리퍼 `n:1`).
- 리퍼가 취소되면 줄을 지운다.
- `MEMOS`는 사용자가 알려 준 문장을 그대로 적는다(환자 이름 포함, 사용자가 정함).

## 2. 다른 조 업데이트(레포팅 엑셀 + 체어배정표)

**2026-12-31까지는 케이스레포팅 엑셀이 기준이다**(체어배정표보다 믿을 만해서 사용자가 정함, 2027-01-02).
- 파일: `49기 1학기 전체 ST 케이스레포팅 최종본`, 소치 시트의 "진행 완료"(발치 · 실란트 · 불소 · RF) 열. 엑셀은 git에 넣지 않는다.
- 12/31까지의 체어배정표로 이 값을 다시 세거나 덮지 않는다. 기준값은 커밋 `ST 현황 갱신: 다른 조 12/31까지 레포팅 엑셀 기준`의 `OTHERS`에 있다.
- 새 레포팅 엑셀을 받으면 그 값으로 통째로 바꾸고, 엑셀 기준일 다음 날부터만 체어배정표에서 센다.

아래 체어배정표 규칙은 **1/1 이후 날짜에만** 쓴다.

**어디서:** 구글 드라이브 "26년 체어배정"(7~12월) · "27년 체어배정"(1월부터) 폴더의 월별 파일(`12월.xlsx` 등). "교수님 방문 일정" 파일은 아니다.
새 달 파일이 생기면 그것도 읽는다. **읽기만 한다. 절대 고치지 않는다.**

**세는 규칙(사용자가 정함):**
- 이름만 적힌 줄은 신청이다. 줄 바탕이 **초록(FF00FF00) 또는 노랑(FFFFFF00)**인 줄만 배정(= 진행)이다.
- 30분 칸마다 4줄이고 한 줄에 한 사람이다. 색은 그 줄의 사람에게만 해당한다.
- 같은 체어에 같은 사람이 이어진 칸이 예약 한 번이다. 예약 한 번에 술식 종류마다 1건: "RF+불소"는 RF 1 + 불소 1.
- 소아치과 칸을 센다. 소아치과 칸이 차서 보철과 · 치주과 칸에 옮겨 적은 소치 술식(PRR · RF · Sealant/FS/Seal · 발치/Ext · 불소/F.app)도 센다.
  보존과의 rf(5급 rf 등)와 구강외과의 ext · OE+발치는 세지 않는다.
- 엑셀 기준일 다음 날(1/1)부터 모든 날을 센다(OE 통계의 "OE 날짜만" 규칙은 여기에 쓰지 않는다).
- `GROUPS`에 있는 사람만 센다. `GROUPS`에 없는 이름은 사용자가 뺀 학생이라 세지 않는다.
  처음 보는 이름이나 오타 같은 이름은 사용자에게 묻는다.
- 사용자가 일부러 뺀 칸은 색이 있어도 세지 않는다(다시 세도 빠지도록 여기에 적어 둔다): 지금은 없음.
  (11월 5일 유지원 불소는 2026-12-18에 뺐지만, 레포팅 엑셀에 완료로 있어 엑셀을 따른다.)

**적는 법:**
- 1/1부터 기준 날짜(보통 오늘)까지의 초록 · 노랑 → 12/31 엑셀 값에 더해 `OTHERS`. PRR은 PRR 그대로 적는다(나누는 건 화면이 한다).
- 기준 날짜 다음 날부터 적힌 술식 → `OTHERS_NEXT`. 초록 · 노랑이면 `"ok":true`, 이름만 있으면 `"ok":false`.
- 체어배정표에서 센 몫은 **매번 1/1부터 다시 센다.** 지난번 `OTHERS`에 더하지 않고 12/31 엑셀 값에 더한다(지난 칸의 색이 나중에 바뀌기도 한다).
- `OTHERS` · `OTHERS_NEXT` 위 주석의 날짜("12/17까지", "12/18 이후")도 새 기준 날짜로 바꾼다.
- 세는 데 만든 엑셀(`소아치과_OE_통계_*.xlsx`)은 git에 넣지 않는다(`.git/info/exclude`에 들어 있다).

## 3. 사람 · 조 · 기준이 바뀔 때

- **새 학생:** `GROUPS`의 조에 넣고 `OTHERS`에 `"이름":{}`부터 넣는다.
- **조 이동:** `GROUPS`에서만 옮긴다.
- **우리 조원 변경:** `MEMBERS`와 `GROUPS["5조"]`를 둘 다 고친다. `MEMBERS` 첫 사람은 우리 조 사람이어야 한다(강조할 조를 여기서 정한다).
- **학생 제외:** `GROUPS` · `OTHERS` · `OTHERS_NEXT`에서 모두 뺀다. 제외 명단은 공개 저장소에 따로 적지 않는다(`GROUPS`에 없으면 제외).
- **기준 변경:** `RULE`(전체 기준), `HALF`(다른 조 "1학기 완료" 기준). 막대 칸과 그래프 칸은 자동으로 따라간다.

## 4. 고친 뒤 점검(매번)

1. 미리보기(`.claude/launch.json`의 `site`)로 `st-status.html`을 열고, 아래 스크립트를 페이지에서 실행한다(브라우저 콘솔 또는 javascript 실행 도구).
   `문제 없음`과 요약이 나와야 한다. 문제가 나오면 고치고 다시 돌린다.
2. 요약 줄을 고치기 전과 비교한다(늘어난 건수가 사용자가 알려 준 것 · 새로 센 것과 맞는지).
3. 통계 탭 화면을 본다: 평균, 조별 평균, 순위, 그리고 바뀐 사람의 카드. 모양을 바꾸지 않았으면 휴대폰 폭(375) 라이트 한 번이면 된다.
4. 사용자에게 바뀐 것을 짧게 알린다(누가 몇 건 늘었는지, 평균이 어떻게 바뀌었는지).
5. 커밋 · 푸시는 사용자가 말할 때만 한다. 메시지 예: `ST 현황 갱신: 다른 조 12/24까지, 장준범 불소 완료`.

```js
(function(){
  var bad = [], TY = ["Sealant","RF","발치","불소"], KEYS = TY.concat("PRR"), inGroup = {};
  function whole(v){ return typeof v === "number" && v >= 0 && v % 1 === 0; }
  Object.keys(GROUPS).forEach(function(g){ GROUPS[g].forEach(function(w){
    if (inGroup[w]) bad.push(w+": 조가 둘("+inGroup[w]+", "+g+")");
    inGroup[w] = g;
  }); });
  var people = MEMBERS.concat(Object.keys(OTHERS));
  people.forEach(function(w){ if (!inGroup[w]) bad.push(w+": GROUPS에 없음 → 조별 평균에서 빠짐"); });
  Object.keys(inGroup).forEach(function(w){ if (people.indexOf(w) < 0) bad.push(w+": MEMBERS · OTHERS에 없음 → 통계에서 통째로 빠짐"); });
  MEMBERS.forEach(function(w){
    if (w in OTHERS) bad.push(w+": 우리 조인데 OTHERS에도 있음");
    if (inGroup[w] && inGroup[w] !== inGroup[MEMBERS[0]]) bad.push(w+": MEMBERS인데 GROUPS에서는 "+inGroup[w]);
  });
  CASES.forEach(function(c, i){
    var at = "CASES "+(i + 1)+"번째("+c.who+")";
    if (MEMBERS.indexOf(c.who) < 0) bad.push(at+": who가 MEMBERS에 없음");
    if (TY.indexOf(c.type) < 0) bad.push(at+": type "+c.type);
    if (c.status !== "완료" && c.status !== "리퍼") bad.push(at+": status "+c.status);
    if ("n" in c && !(whole(c.n) && c.n > 0)) bad.push(at+": n "+c.n);
  });
  Object.keys(OTHERS).forEach(function(w){ Object.keys(OTHERS[w]).forEach(function(k){
    if (KEYS.indexOf(k) < 0) bad.push("OTHERS "+w+": 모르는 종류 "+k);
    if (!whole(OTHERS[w][k])) bad.push("OTHERS "+w+": "+k+" 값 "+OTHERS[w][k]);
  }); });
  Object.keys(OTHERS_NEXT).forEach(function(w){
    if (!(w in OTHERS)) bad.push("OTHERS_NEXT "+w+": OTHERS에 없음");
    OTHERS_NEXT[w].forEach(function(a){
      a.types.forEach(function(t){ if (KEYS.indexOf(t) < 0) bad.push("OTHERS_NEXT "+w+": 모르는 종류 "+t); });
      if (typeof a.ok !== "boolean") bad.push("OTHERS_NEXT "+w+" "+a.date+": ok 가 true/false 가 아님");
    });
  });
  Object.keys(MEMOS).forEach(function(w){ if (MEMBERS.indexOf(w) < 0) bad.push("MEMOS "+w+": MEMBERS에 없음"); });
  if (bad.length) return bad;
  /* 요약: 고치기 전과 비교해서 늘어난 건수가 맞는지 본다 */
  var all = everyone(), raw = {};
  KEYS.forEach(function(k){ raw[k] = 0; });
  Object.keys(OTHERS).forEach(function(w){ KEYS.forEach(function(k){ raw[k] += OTHERS[w][k] || 0; }); });
  var ours = {}; TY.forEach(function(k){ ours[k] = 0; });
  all.slice(0, MEMBERS.length).forEach(function(m){ TY.forEach(function(k){ ours[k] += m.done[k]; }); });
  var summary = all.length+"명 · 평균 "+STAT_COLS.map(function(c){ return c[0]+" "+dec1(avgOf(all, c[1])); }).join(" · ")
    + " | 다른 조 원래 건수 "+KEYS.map(function(k){ return k+" "+raw[k]; }).join(" ")
    + " | 우리 조 완료 "+TY.map(function(k){ return k+" "+ours[k]; }).join(" ");
  return "문제 없음 · "+summary;
})()
```

## 하지 말 것

- 통계 숫자(평균 · 순위 · 그래프 값)를 코드나 화면에 직접 적기 → 전부 데이터에서 계산된다.
- 체어배정표 파일 고치기 → 읽기만.
- 다른 조 건수를 지난번 `OTHERS`에 더하기 → 12/31 엑셀 값에, 1/1부터 다시 센 건수를 더한다.
- 12/31까지의 건수를 체어배정표로 다시 세기 → 레포팅 엑셀이 기준.
- 우리 조를 체어배정표에서 세기 → 사용자가 알려 준 것만.
