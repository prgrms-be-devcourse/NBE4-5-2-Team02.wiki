<h2>커밋 컨벤션: Conventional Commits</h2>
<ul>
<li>커밋 유형별 이모지 매핑</li>
</ul>

커밋 유형 | 이모지 | 코드 | 사용 예시
-- | -- | -- | --
feat | ✨ | :sparkles: | 기능 추가
fix | 🐛 | :bug: | 버그 수정
docs | 📚 | :books: | 문서 업데이트
style | 💄 | :lipstick: | 코드 포맷팅/코스메틱 변경
refactor | ♻️ | :recycle: | 코드 리팩토링
test | ✅ | :white_check_mark: | 테스트 코드 추가
chore | 🔧 | :wrench: | 빌드/설정 변경

```bash
# 좋은 예
git commit -m "✨ feat: 사용자 프로필 편집 기능 추가"

# 나쁜 예
git commit -m "🚀 기능 추가"  # 유형 명시 누락!!! < 꼭 적어서 무슨 내용인지 알아볼 수 있도록 해 주세요
```

<h2>라벨 체계</h2>

라벨 | 이모지 | 용도
-- | -- | --
feature | ✨ | 신규 기능 개발 (백엔드)
style | 💄 | 신규 페이지 개발 (프론트엔드)
refactor | ♻️ | 코드 리팩토링
hotfix | 🐛 | 긴급 수정
docs | 📚 | 문서 관련

## 🎡 작업 흐름

1. `main`에서 새 브랜치 생성 (기능 개발 시 반드시 브랜치를 생성)
    
    ```bash
    git checkout -b feat/new-feature
    
    ```
    
2. 주기적 커밋 & 원격 저장소 푸시
3. **Pull Request(PR)** 생성 → 코드 리뷰 진행
4. **Squash and Merge**로 병합 → 코드 확인 후 코멘트 달기, 두 번째 검증자가 검증 완료했으면 Merge 해 주세요
5. **자동 브랜치 삭제 활성화**
GitHub 저장소 Settings → Merge Button → ☑️ Automatically delete head branches