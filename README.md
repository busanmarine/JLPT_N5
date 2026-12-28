# JLPT_N5

`JLPT N5 일본어` 시리즈의 **음성 파일 + 팟캐스트 RSS 피드** 저장소입니다.
`JapanRadio` 앱의 **JLPT N5 일본어** 강좌가 이 저장소의 `n5/feed.xml` 을 읽습니다.

- 피드 주소 (raw): `https://raw.githubusercontent.com/busanmarine/JLPT_N5/main/n5/feed.xml`
- 파일: `n5/n5-01.mp3` ~ (전 24편 예정)

## 규칙

1. **파일 이름은 영문·숫자만** 씁니다 (URL 안전): `n5/n5-01.mp3`, `n5/n5-02.mp3` …
   한글·공백·특수문자는 URL 인코딩 문제와 앱 재생 오류를 만들 수 있습니다.
2. **피드에는 Part 01 → Part 24 처럼 오름차순으로** `<item>` 을 적습니다.
   `JapanRadio` 의 RSS 파서는 피드에 적힌 순서를 그대로 회차 목록·재생 순서로 씁니다.
   새 회차는 목록 맨 끝에 붙이고, `<guid>` 는 한번 정한 값을 바꾸지 않습니다 — 이어듣기 기록이 guid 로 이어집니다.
3. `<enclosure url="…" length="파일의 정확한 바이트 크기" type="audio/mpeg" />` —
   `length` 는 `stat -c %s <파일>` 값과 같아야 합니다.
4. `<itunes:duration>` 은 초(정수)로 적습니다. 예: 9분 59초 → `599`.
5. `<itunes:episode>` 는 Part 번호와 같게 둡니다 (1, 2, … 24).

## 새 회차 추가 방법 (n5-02 … n5-24)

1. MP3 를 `n5/n5-02.mp3` 처럼 다음 번호로 올립니다.
2. `n5/feed.xml` 의 마지막 `<item>` 뒤에 같은 형식으로 새 `<item>` 을 붙입니다.
   - `<title>Part 02 · …</title>`
   - `<guid isPermaLink="false">japan-n5-n5-02</guid>`
   - `<enclosure url="https://raw.githubusercontent.com/busanmarine/JLPT_N5/main/n5/n5-02.mp3" length="<바이트>" type="audio/mpeg" />`
   - `<itunes:duration>초</itunes:duration>`, `<itunes:episode>2</itunes:episode>`
3. 커밋·푸시하면 앱에서 새 회차만 자동으로 내려옵니다 (앱 업데이트 불필요).
4. 올린 뒤 확인:
   ```bash
   curl -sI https://raw.githubusercontent.com/busanmarine/JLPT_N5/main/n5/feed.xml | head -1
   curl -sI -H "Range: bytes=0-1023" https://raw.githubusercontent.com/busanmarine/JLPT_N5/main/n5/n5-02.mp3 | head -1
   ```
