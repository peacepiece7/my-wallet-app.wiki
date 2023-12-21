# commit convention

## Prefix

커밋 앞에 `[<패키지명>]`을 붙입니다.

## Type

prefix 다음 공백을 두고 type을 작성합니다.

- feat : 새로운 기능 추가
- fix : 버그 수정
- chore : 빌드, 패키지, 환경 설정 등
- style : 포멧 변경, css 스타일 수정
- test : 테스트 코드

## 커밋 내용

이슈를 발행했다면 이슈 번호를 커밋 메시지에 포함합니다.

최종적으로 다음과 같이 작성합니다.

1. [front] feat : add sign up page #12
2. [common] chore : readme 내용 추가
3.

```bash
[admin] fix : fix typo
- src/index.tsx : ~를 ~로 수정
- src/components/Nav.tsx : ~를 ~로 수정
```

[참고 링크](https://velog.io/@archivvonjang/Git-Commit-Message-Convention)