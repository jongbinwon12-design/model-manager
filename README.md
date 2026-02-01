# ComfyUI Model Manager

GitHub API를 사용해서 ComfyUI 모델을 웹에서 관리하는 완전 자동화된 웹 앱입니다.

## 🎯 주요 기능

✅ default.sh 파일을 읽어서 현재 모델 목록 표시  
✅ 웹에서 URL + 이름 입력하면 자동으로 추가 & 커밋  
✅ 모델 삭제 기능  
✅ 5가지 모델 타입 지원:
- Checkpoints
- LoRAs
- VAEs
- Upscale Models
- ControlNet Models

## 📋 사전 준비사항

### 1. GitHub Personal Access Token 생성

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. "Generate new token (classic)" 클릭
3. Note: 원하는 이름 입력 (예: "ComfyUI Model Manager")
4. Expiration: 원하는 기간 선택
5. 권한 선택:
   - ✅ **repo** (전체 체크)
6. "Generate token" 클릭
7. **생성된 토큰을 안전한 곳에 복사** (페이지를 떠나면 다시 볼 수 없습니다!)

## 🚀 사용 방법

### 방법 1: 로컬에서 직접 실행

1. `model-manager/index.html` 파일을 브라우저로 열기
2. GitHub 정보 입력:
   - GitHub Username
   - Repository Name
   - Personal Access Token
3. "모델 불러오기" 클릭

### 방법 2: GitHub Pages로 배포

#### Step 1: 파일 업로드

```bash
# 현재 레포지토리로 이동
cd your-repo

# model-manager 디렉토리가 이미 있는지 확인
# 없다면 생성하고 index.html 파일 복사

# Git에 추가
git add model-manager/
git commit -m "Add ComfyUI Model Manager web app"
git push
```

#### Step 2: GitHub Pages 활성화

1. GitHub 레포지토리 페이지로 이동
2. Settings → Pages
3. Source 설정:
   - Branch: `main` (또는 `master`)
   - Folder: `/ (root)`
4. Save 클릭

#### Step 3: 접속

몇 분 후 다음 URL로 접속:
```
https://your-username.github.io/your-repo/model-manager/
```

## 💡 사용 예시

### 1. 새 모델 추가

1. 원하는 모델 타입 탭 선택 (Checkpoints, LoRAs 등)
2. Civitai URL 입력
   ```
   https://civitai.com/api/download/models/12345?type=Model&format=SafeTensor
   ```
3. (선택사항) 파일명 입력
   ```
   my_awesome_model_v2.safetensors
   ```
4. "추가 및 커밋" 버튼 클릭
5. ✅ 자동으로 GitHub에 커밋됩니다!

### 2. 모델 삭제

1. 삭제하려는 모델의 "삭제" 버튼 클릭
2. 확인 대화상자에서 "확인" 클릭
3. ✅ 자동으로 GitHub에 커밋됩니다!

## 🔒 보안

- Personal Access Token은 브라우저의 LocalStorage에 저장됩니다
- 토큰은 절대 서버로 전송되지 않습니다
- 모든 API 호출은 브라우저에서 직접 GitHub API로 이루어집니다

⚠️ **주의**: 공용 컴퓨터에서 사용 후에는 브라우저 데이터를 삭제하세요!

## 🛠️ 기술 스택

- 순수 HTML/CSS/JavaScript (프레임워크 없음)
- GitHub REST API
- LocalStorage (설정 저장용)

## 📝 파일 구조

```
model-manager/
├── index.html          # 메인 웹 앱
└── README.md          # 이 문서
```

## 🐛 문제 해결

### "파일을 불러올 수 없습니다" 오류

- GitHub Username, Repository Name이 정확한지 확인
- Personal Access Token의 `repo` 권한이 있는지 확인
- `config/provisioning/default.sh` 파일이 레포지토리에 존재하는지 확인

### "커밋 실패" 오류

- Personal Access Token이 만료되지 않았는지 확인
- 인터넷 연결 상태 확인
- GitHub의 rate limit에 도달하지 않았는지 확인

### 설정이 저장되지 않는 경우

- 브라우저의 LocalStorage가 활성화되어 있는지 확인
- 시크릿/프라이빗 모드가 아닌지 확인

## 📄 라이선스

MIT License

## 🤝 기여

이슈나 풀 리퀘스트는 언제나 환영합니다!

---

Made with ❤️ for ComfyUI users
