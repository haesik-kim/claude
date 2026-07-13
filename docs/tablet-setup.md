# 안드로이드 태블릿 로컬 저장소 & 원격 세션 동기화 가이드

이 문서는 안드로이드 태블릿에 이 저장소를 로컬로 clone하고, Claude Code 원격 세션과
동기화하는 방법을 정리한 것입니다.

## 핵심 개념

태블릿과 원격 세션(클라우드 컨테이너)은 **직접 연결되지 않습니다.**
둘 다 GitHub을 "중간 허브"로 거쳐서만 동기화됩니다.

```
   태블릿 (Termux)                 GitHub                원격 세션
   ~/claude          ── push ──▶  haesik-kim/claude  ◀── push ──   컨테이너
                     ◀── pull ──                     ── pull ──▶
```

---

## 1. 태블릿 초기 설정 (Termux)

### Termux 설치
- **F-Droid**에서 설치 (Google Play 버전은 오래됨)
- https://f-droid.org/en/packages/com.termux/

### git & GitHub CLI 설치
```bash
pkg update && pkg upgrade
pkg install git gh
```

### 설치 확인
```bash
git --version
gh --version
```

### GitHub 로그인
```bash
gh auth login
```
- `GitHub.com` → `HTTPS` → `Login with a web browser`
- 화면의 one-time code를 브라우저에 붙여넣어 승인

---

## 2. 저장소 clone

```bash
cd ~
git clone https://github.com/haesik-kim/claude.git
cd claude
```

### 작업 브랜치로 전환
```bash
git fetch origin
git checkout claude/local-repo-tablet-vkl0e0
```

---

## 3. 동기화 흐름

### 원격 세션 → 태블릿 (내려받기)
원격 세션에서 push한 내용을 태블릿에서 받습니다.
```bash
cd ~/claude
git checkout claude/local-repo-tablet-vkl0e0
git pull origin claude/local-repo-tablet-vkl0e0
```

### 태블릿 → 원격 세션 (올리기)
태블릿에서 수정한 내용을 GitHub에 올립니다.
```bash
cd ~/claude
git add .
git commit -m "태블릿에서 수정한 내용"
git push origin claude/local-repo-tablet-vkl0e0
```
그 후 원격 세션에서 `git pull`로 받으면 됩니다.

---

## 4. 지켜야 할 습관 3가지

1. **작업 시작 전엔 항상 `git pull` 먼저** — 충돌 방지
2. **한쪽씩 번갈아 작업** — 핑퐁 방식으로 하면 충돌이 거의 없음
3. **같은 브랜치 사용** — 태블릿과 원격 세션 모두
   `claude/local-repo-tablet-vkl0e0` 브랜치를 봐야 동기화됨

---

## 5. 충돌(conflict) 발생 시

`git pull` 시 `CONFLICT` 메시지가 뜨면 같은 파일의 같은 부분을
양쪽에서 고친 것입니다. 메시지를 확인하고 충돌 부분을 수동으로
정리한 뒤 다시 add/commit 합니다.

---

## 참고

- **비공개 저장소 인증**: GitHub은 비밀번호를 받지 않으므로
  `gh auth login` 또는 Personal Access Token 사용
- **파일 편집**: Termux의 `nano`/`vim`, 또는 Acode 같은 안드로이드
  코드 에디터 앱 사용
- **원격 컨테이너는 일회성**: 작업 결과는 반드시 push로 GitHub에
  보관해야 유지됨
