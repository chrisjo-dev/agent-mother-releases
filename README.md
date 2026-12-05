<p align="center"><img src="icon.png" width="128" alt="Agent Mother 아이콘"></p>

# Agent Mother (에이전트 마더)

맥북 노치가 엄마가 되어, 일하고 있는 AI 세션들을 아이처럼 데리고 있는 맥 앱입니다.

- Claude나 Codex 세션이 생기면 엄마 옆구리에서 아이가 뿅 태어납니다.
- 아이는 메뉴 막대 안에서 눈을 굴리며 일합니다.
- 내 답을 기다리는 아이는 주황 점을 달고 나를 쳐다봅니다.
- 일을 끝낸 아이는 웃으며 인사하고 엄마 품으로 돌아갑니다.

## 받기

**[AgentMother.dmg 받기](https://github.com/chrisjo-dev/agent-mother-releases/releases/latest/download/AgentMother.dmg)** (무료)

지난 판과 바뀐 점은 [릴리스 목록](https://github.com/chrisjo-dev/agent-mother-releases/releases)에 있습니다.

## 설치

1. 받은 `AgentMother.dmg`를 엽니다.
2. Agent Mother를 응용 프로그램 폴더로 끕니다.
3. 처음 열면 "확인되지 않은 개발자"라며 막힙니다. 애플 개발자 인증서 없이 만든 무료 앱이라서 그렇습니다. 시스템 설정 > 개인정보 보호 및 보안에서 "그래도 열기"를 누르거나, 터미널에서 아래 한 줄을 돌립니다.

```bash
xattr -dr com.apple.quarantine "/Applications/Agent Mother.app"
```

## 쓰는 법

- Dock에는 나오지 않고 노치에 뜹니다. 노치가 없는 화면이면 위 가운데에 작은 엄마가 생깁니다.
- 엄마에 마우스를 올리거나 `⌃⌥M`을 누르면 세션이 타일로 펼쳐지고, 누르면 그 세션이 열립니다.
- 엄마를 오른쪽 클릭하면 "로그인할 때 켜기"와 "끝내기"가 있습니다.

## 필요한 것

- macOS 14 이상, 애플 칩과 인텔 맥 모두
- Claude 데스크톱 앱이나 Claude Code, Codex 가운데 쓰는 것

세션 기록은 이 맥 안에서만 읽고 밖으로 보내지 않습니다.

## 이 저장소

설치 파일을 나눠 주는 곳입니다. 소스 코드는 여기에 없습니다.
