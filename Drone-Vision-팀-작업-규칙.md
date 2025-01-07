# 팀 작업 규칙 및 컨벤션

## 1. 명명 규칙 (Naming Conventions)

### 1.1 파일명
- **Kebab Case** 사용 (띄어쓰기가 필요한 경우)
```
✅ 올바른 예시:
- drone-light-mode-front.jpg
- home-login-hook.tsx
- user-data.ts

❌ 잘못된 예시:
- aaa01.jpg
- 0001.jpg
- download(3).jpg
```

### 1.2 함수 및 객체
- **Camel Case** 사용
```typescript
✅ 올바른 예시:
- getUserData()
- handleSubmit()
- isLoading
```
- 함수명은 동작을 명확히 표현
- 주석 최소화, 직관적인 네이밍 지향

### 1.3 타입 및 컴포넌트
- **Pascal Case** 사용
```typescript
✅ 올바른 예시:
- UserProfile
- LoginButton
- AuthContext
```

<br>

## 2. Pull Request 규칙

### 2.1 PR 제목 형식
```
[페이지명] 구현 기능 제목
```

### 2.2 PR 내용 작성
- **구현 기능 요약**
  - 주요 변경사항 목록
  - 영향을 받는 페이지/컴포넌트

- **기술적 이슈**
  - 발생한 문제점
  - 해결 방법 및 과정
  - 참고 자료 링크


<br>

## 3. 일일 업무 프로세스

### 3.1 오전 미팅 (10:00)
- 일일 목표 설정
- 작업 보드 업데이트
- 이슈 공유

### 3.2 마감 회의 (17:00-18:00)
- 진행상황 리뷰
- 코드 리뷰
- 기술 이슈 논의


<br>

## 4. 코드 리뷰 프로세스
- **목요일 18:00**: 주간 코드 리뷰 마감
- **금요일**: 멘토링 기반 피드백 적용


<br>

## 5. 커밋 컨벤션
```
[커밋유형] 작업 내용을 작성합니다.

[docs] 문서 작성/수정
[design] UI/UX 디자인 변경
[feat] 새로운 기능
[fix] 버그 수정
[style] 코드 포맷팅
[refactor] 코드 리팩토링
[rename] 파일/폴더명 변경
[remove] 파일/폴더 삭제
[test] 테스트 관련
[chore] 빌드, 설정 변경
```