# 트리젠 스튜디오 | TreeGen Studio 한국어판

브라우저에서 나무, 관목, 풀, 꽃, 바위와 풍경을 만드는 절차적 3D 모델 편집기입니다. [SamG-Coder/ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree)의 비공식 한국어판이며, [원본 README](README.en.md)와 [원본 튜토리얼 및 다운로드](https://samg-coder.github.io/ProcThreeTree/docs/)를 함께 볼 수 있습니다.

## 빠른 시작

1. 왼쪽 **에셋 라이브러리**에서 나무를 선택합니다. `English Oak`처럼 프리셋 이름은 원문으로 검색할 수 있습니다.
2. 오른쪽 **속성 패널**의 **형태**, **재질**, **장면**에서 크기, 가지, 잎, 나무껍질과 조명을 바꿉니다. 같은 프리셋에서 시드만 바꿔도 다른 변형을 만들 수 있습니다.
3. **저장**은 나중에 다시 편집할 수 있는 JSON 레시피를 저장합니다. 3D 모델이 필요하면 **내보내기 → 3D 모델 · 바이너리(GLB)** 를 선택하세요. Unity, Unreal Engine, Godot은 원본이 제공하는 엔진 플러그인과 `.treegen` 내보내기를 사용할 수 있습니다.
4. **숲**은 여러 식물을 배치하는 모드입니다. **작업 공간 → 가지 그리기**에서는 직접 가지를 그리거나 모양을 다듬을 수 있습니다.

### 영어 문장으로 나무 만들기

**문장으로 나무 만들기**를 누른 뒤 영어로 설명하거나 예시 버튼을 고르세요. 예: `A 12 m English Oak with Silver Birch bark and Japanese Maple leaves, seed 42`. 문장을 해석하는 모델은 이 브라우저에서 실행되며 영어 입력용입니다. 생성 버튼을 누르기 전에 형태, 잎, 나무껍질이 원하는 조합인지 확인하세요.

## 한국어판 화면

![한국어 편집기 화면](docs/ko/editor.png)

![한국어 내보내기 메뉴](docs/ko/export.png)

![영어 문장 입력과 한국어 해석 결과](docs/ko/prompt.png)

## 실행 및 빌드

WebGL2를 지원하는 브라우저가 필요합니다. 오프라인으로 쓰려면 아래 빌드의 `dist/TreeGen.html`을 열면 됩니다. 네트워크에서 라이브러리나 한글 글꼴을 불러올 필요는 없습니다.

```sh
npm ci
npm run dev           # 개발용 Vite 서버
npm run build         # dist/에 웹 빌드 및 TreeGen.html 생성
npm run build:pages   # 브랜치 기반 Pages용 루트 index.html 갱신
```

편집 화면은 Three.js와 WebGL2를 사용합니다. 표시 문구와 글꼴만 변경했고, 수종 ID, 레시피 JSON 필드, 파일 형식, 생성 규칙과 모델은 원본 그대로입니다. 자주 쓰는 메뉴, 필터, 속성 패널, 내보내기와 문장 입력 안내를 옮겼습니다. 프리셋 이름과 학명, 일부 동적 메시지 및 고급 도구, 영문 튜토리얼, 엔진 플러그인 UI는 번역 범위에 포함되지 않습니다.

## 라이선스 및 출처

- 소프트웨어: [MIT](LICENSE), SamG-Coder 및 기여자.
- 영어 문장 해석 모델: [Apache 2.0](editor/tree-prompt/LICENSE-2.0.txt), [변경 고지](editor/tree-prompt/NOTICE.md).
- 현장 참고 자료: [데이터 출처와 별도 라이선스](src/studies/NOTICE.md).
- 한글 글꼴: Noto Sans KR의 한글 글리프를 추려 포함한 TreeGen Hangul, [SIL Open Font License 1.1](editor/fonts/OFL-NotoSansKR.txt).
