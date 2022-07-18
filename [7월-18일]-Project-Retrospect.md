## Will Todo

1. Vite + React + Typescript + Recoil + React-Query 환경 설정
2. 요구 사항 분석
    - 전체 요구 사항 체크리스트 만들기
3. 1 Day 체크리스트 만들기 
4. 1 Day 체크리스트 해결하기
## 요구사항 분석

### 0. 레이아웃

### Header

- Login
    - Logo
    - Home
    - (Icon)New Article
    - (Icon)Settings
    - Username
- Not Login
    - Logo
    - Home
    - Sign in
    - Sign up

### Footer

- (Icon)Fork on Github

## 1. 초기화면

- Login
    - No Banner
    - Your Feed
        - 팔로우를 한 사람 게시글 까지 보여짐
    - Global Feed
    - Popular tags
    - 태그 클릭시 Tabs 에 해당 태그 추가
- Not Login
    - Banner
    - Global Feed
    - Popular tags
    - 태그 클릭시 Tabs 에 해당 태그 추가

## 2. 로그인 화면

- Title
- Sub Title (sign up 연결 a tag)
- Input (Email)
- Input (Password)
- Button (Sign in)
- 라우터 변경 (login)

## 3. 회원가입 화면

- Title
- Sub Title (sign in 연결 a tag)
- Input (Username)
- Input (Email)
- Input (Password)
- Button (Sign Up)
- 라우터 변경 (register)

## 4. 설정 화면

- Title
- Input (url of profile picture)
- Input (username 변경)
    - Default: 현재 유저네임
- Textarea (자기소개)
- Input (email)
- Input (type=password)
- button (update settings)
- button (logut)
- 라우터 변경 (settings)

## 5. 게시글 등록 화면

- Input (Title)
- Input (article 설명)
- Textarea (article MD)
- Input (Tags)
- Tag List
- Button (등록)

## 6. 게시글 화면

- 본인
    - TItle
    - Profile ( 프로필 사진 / 유저네임 / date / buttons )
    - Article
    - Tag List
    - Profile ( 프로필 사진 / 유저네임 / date / buttons )
    - Comment (textarea, button)
- 타인
    - TItle
    - Profile ( 프로필 사진 / 유저네임 / date / buttons[follow, favorite] )
    - Article
    - Tag List
    - Profile ( 프로필 사진 / 유저네임 / date / buttons )
    - Comment (textarea, button)

## 6. 프로필 화면

- Profile ( 프로필 사진 / 유저네임  )
- Edit Profile Settings
- MY articles
- Favorited Articles
- Article List Item

---

### 공통 부분 컴포넌트 만들 수 있으면 먼저 고려하는게 좋을 것 같다.

1. Article Item (게시글 하나)
2. Profile 
3. Tabs (탭 넘기는 것들)
4. Tag (태그)
5. Button (버튼)
6. Input
7. TextArea
8. Comment
    1. Main - Textarea / Div
    2. Bottom - Button / Profile (픽쳐, 유저네임, date, deletebtn)