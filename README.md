# quick-asks

입력창 위에 자주 쓰는 부탁 버튼 4개를 띄운다. 누르면 문장이 입력창에 채워지고, 전송은 직접 한다.

| 버튼 | 입력창에 들어가는 문장 |
|---|---|
| 오늘 할 일 정리 | 오늘 할 일 정리해줘 |
| 이 표 세줄 요약 | 이 표 세줄로 요약해줘 |
| 답장 초안 | 이 메일 답장 초안 써줘 |
| AI 협업 | AI팀이랑 같이 검토해줘: (뒤에 내용을 이어 쓴다) |

## 설치

터미널 세션 입력창에서:

```
/plugin install quick-asks --marketplace myflora05-max/quick-asks
```

`Add marketplace?`에 `y`, 범위는 user(맨 위)에서 Enter.

셸에서:

```
claude plugin install quick-asks --marketplace myflora05-max/quick-asks
```

데스크톱 앱: 입력창 옆 + → Plugins → Add marketplace에 `myflora05-max/quick-asks` → Add plugin.

비공개 저장소라서, 설치하는 컴퓨터에 github.com 인증(SSH 키, 또는 `gh auth login` 후 `gh auth setup-git`)이 미리 있어야 한다.
