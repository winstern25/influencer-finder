# 인플루언서 탐색기

Claude AI 기반 인플루언서 분석 도구입니다.

## 기능
- 조건 검색 (카테고리, 팔로워, 참여율, 예산 등)
- 자연어 검색 ("뷰티 마이크로 인플루언서 찾아줘" 방식)
- 인스타그램 계정 직접 분석
- 상세 인플루언서 리포트 (적합도, 오디언스, 협업 비용 등)
- 협업 제안서 초안 자동 생성

## 배포 방법 (Vercel — 무료)

### 1. GitHub에 올리기
1. https://github.com 에서 새 저장소(repository) 생성
2. 이 폴더 전체를 업로드 (Upload files 버튼)

### 2. Vercel 배포
1. https://vercel.com 가입 (GitHub 계정으로 로그인)
2. "Add New Project" → GitHub 저장소 선택
3. 설정 변경 없이 "Deploy" 클릭
4. 완료! `https://프로젝트명.vercel.app` 주소 자동 생성

### 3. 앱 사용
1. 배포된 URL 접속
2. Anthropic API 키 입력 (https://console.anthropic.com 에서 발급)
3. 검색 시작

## API 키 발급
1. https://console.anthropic.com 접속
2. 회원가입 또는 로그인
3. 좌측 "API Keys" → "Create Key"
4. 생성된 키(sk-ant-...)를 앱에 입력

## 파일 구성
- `index.html` — 전체 앱 (단일 파일)
- `vercel.json` — Vercel 배포 설정
- `README.md` — 이 파일

## 주의사항
- API 키는 브라우저 세션에만 저장되며 서버로 전송되지 않습니다
- 인스타그램 공식 API 미연동으로 실제 데이터 수집은 불가하며, AI 추정 분석입니다
- 유튜브 실제 데이터 연동은 YouTube Data API 키 추가 발급 후 별도 개발 필요
