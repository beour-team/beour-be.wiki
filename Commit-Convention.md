## 커밋 컨벤션
### **Commit Message Format**
```text
[#이슈번호] <type> : <subject>      - subject line

<body>                              - message body

<footer>                            - message footer
```

**Subject line**

- **필수**
- 변경 사항에 대한 간단한 설명
- 현재 시제로 작성(ex. “추가”, “수정”, “구현”)
- 마침표 `.`  사용 안 함
- 최대 70자

**Message body**

- 선택 사항
- 수정 이유와 전후 비교 설명
- 현재 시제로 작성
- 70자 이상일 경우 줄바꿈

**Message footer**

- 해당 커밋에 관련된 이슈 번호 명시 - 관련 이슈 자동 연결
- 하위 호환이 깨지는 변경이 있을 경우 명시
- 공동 작업자 있을 경우 작성자 추가
- 문서 링크, 배포 주의사항이 있을 경우 명시
<br>

💡**type 종류**

| 타입 | 설명 |
| --- | --- |
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `!HOTFIX` | 긴급 수정 사항 |
| `refactor` | 코드 리팩토링 (기능 변경 X) |
| `style` | 코드 스타일, 포맷 변경 (기능 영향 X) |
| `docs` | 문서 수정 (README 등) |
| `comment` | 코드 주석 추가/수정 |
| `test` | 테스트 코드 추가/수정 |
| `rename` | 파일 또는 폴더명 변경 |
| `move` | 파일 또는 폴더 이동 |
| `remove` | 파일 삭제 |
| `chore` | 빌드 설정, 의존성 변경 등 기타 작업 |
| `!BREAKING CHANGE` | 하위 호환이 깨지는 주요 변경사항 |
<br>

**📌footer 주요 키워드**

- **`Closes`, `Fixes` , `Resolves`** : 해당 이슈 자동으로 닫음

- **`Related to`, `Refs`** : 관련은 있지만 이슈를 닫지는 않음

- `BREAKING CHANGE` : 중요한 변경사항 강조

- `Co-authored-by` : 공동 작업자 명시
<br>

💡**Commit Message 예시**

```
[#23] feat: 공간 찜하기 기능 구현

- 찜 버튼 클릭 시 서버로 공간 ID 전달
- 사용자가 찜한 공간 리스트 조회 가능

Closes #23
```

```
[#10] fix: 비밀번호 검증 오류 수정

- 비밀번호 길이 조건 로직 버그 수정
- 유효성 메시지 개선

BREAKING CHANGE: 프론트에 전달되는 메시지 포맷이 변경됨
```