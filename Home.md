# 🪐커밋 컨벤션 

## prefix

prefix 다음 공백을 두고 type을 작성합니다.

- feat : 새로운 기능 추가
- fix : 버그 수정
- chore : 빌드, 패키지, 환경 설정 등
- style : 포멧 변경, css 스타일 수정
- test : 테스트 코드

## 커밋 내용

최종적으로 다음과 같이 작성합니다.

- feat[front] : add sign up page #12
- chore : readme 내용 추가
- feat[greenbean-pack] : useIsMoblie hook 테스트 케이스 추가
- 상세내용이 있을 경우
```bash
fix[admin] : typo 수정
- src/index.tsx : ~를 ~로 수정
- src/components/Nav.tsx : ~를 ~로 수정
```

# 📝깃-깃헙 전략

## 프로젝트 개발 프로세스

다음 순서로 개발을 진행합니다.

1. 이슈를 발행합니다.
2. feature 브랜치 에서 개발 후 dev 브랜치로 머지합니다. (pre-commit, pre-push 훅으로 lint, typecheck 됩니다.)
3. dev 브랜치로 PR합니다. (e2e, lint, typecheck를 합니다.)
4. 머지 후 vercel의 preview로 수동 QA를 진행합니다.
5. 최종적으로 main 브랜치로 PR 후 머지하여 배포합니다. PR 앞에 [Release]를 붙여서 어떤 기능이 추가된 배포 버전임을 작성합니다. 버저닝은 따로 하지 않습니다.

## 모듈 (npm에 배포하는 패키지)

모듈은 feature 브랜치에서 개발 후 main으로 머지하거나, main에 바로 추가합니다.

git branch tag로 버전을 명시해줘야 합니다.

모듈은 e2e 테스트가 없기 때문에 로컬에서 unit-test만 진행합니다. (husky에 pre-commit으로 등록 되어 있습니다.)
