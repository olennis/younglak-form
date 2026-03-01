# 제주 영락교회 청장년부 모임 신청 폼

## 배포 방법 (GitHub Pages + Formspree)

### 1단계: Formspree 설정 (이메일 알림)

1. [https://formspree.io](https://formspree.io) 접속 → 무료 가입
2. **+ New Form** 클릭 → 이름 입력 (예: `영락교회 신청서`) → 이메일 알림 받을 주소 설정
3. 생성된 엔드포인트 URL 복사 (예: `https://formspree.io/f/xyzabcde`)
4. `index.html` 파일에서 아래 부분 수정:
   ```js
   const FORMSPREE_URL = "https://formspree.io/f/YOUR_FORM_ID";
   //                                               ^^^^^^^^^^^^^ 여기에 붙여넣기
   ```

### 2단계: GitHub 저장소 생성 및 배포

```bash
# 1. GitHub에서 새 저장소 생성 (예: jeju-yeongnak-form)

# 2. 로컬에서 git 초기화 및 push
git init
git add .
git commit -m "초기 커밋: 청장년부 모임 신청 폼"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/jeju-yeongnak-form.git
git push -u origin main

# 3. GitHub 저장소 → Settings → Pages
#    Source: Deploy from a branch
#    Branch: main / (root)
#    Save 클릭
```

5~10분 후 `https://YOUR_USERNAME.github.io/jeju-yeongnak-form` 으로 접속 가능

---

## 무료 한도

| 서비스 | 무료 한도 |
|--------|-----------|
| Formspree | 월 50건 제출 |
| GitHub Pages | 무제한 (공개 저장소) |
