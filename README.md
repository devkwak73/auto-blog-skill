# auto-blog-setup — Claude Code Skill

AI 자동 블로그를 **처음부터 완성**해주는 Claude Code 스킬.

인터뷰 → API 키 발급 → 코드 커스터마이징 → 배포 → 첫 포스팅까지 **모두 자동**으로 진행합니다.

---

## 설치

```bash
# 글로벌 설치 (어느 디렉토리에서든 사용 가능)
curl -sL https://raw.githubusercontent.com/devkwak73/auto-blog-skill/main/auto-blog-setup.md \
  -o ~/.claude/skills/auto-blog-setup.md
```

---

## 사용법

```bash
# Claude Code 실행 후
/auto-blog-setup
```

---

## 스킬이 안내하는 것

| 단계 | 내용 |
|---|---|
| 인터뷰 | 블로그 주제, 이름, 저자, 독자, 언어 설정 |
| LLM 선택 | Gemini Flash (무료) / GPT-4o mini / Claude Haiku |
| 이미지 | Unsplash / Pexels / DALL-E 3 / 없음 |
| 배포 스택 | Vercel+Neon (무료) / Vercel+Supabase (무료) / Railway / VPS |
| 디자인 | 5가지 테마 선택 |
| 자동화 | 서버 세팅 → DB 생성 → 테이블 생성 → 빌드 → 첫 포스팅 3개 |

---

## 기반 프로젝트

이 스킬은 [부놈의 경매이야기](https://blog.easyhelper.kr) 블로그 시스템을 기반으로 만들어졌습니다.
