1. 크롤링 -> DB - 박주연
  - 네이버 블로그 크롤링 후 DB 에 텍스트, 이미지 저장
  - insert into blog(url, content, image, created_date) values('https://blog.naver.com/23423', 'xxx', '', NOW());
  - 액션아이템
  	python 코드에서 mysql blog 테이블에 insert 해보기

2. 데이타 분석 (배너 이미지, 텍스트) - 백채은, 박주연, 김재훈
  - 광고, 협찬 포스팅 필터링 후 DB 에 저장
  - php 배너 필터링하기. 
  - image 배너 OCR 가능성 조사해보기
  - text 필터링 조사해보기
  select * from blog where score is null;
  for blog in blogs:
	blog 분석하기
	update blog set score = (0 or 1), keywords = ',' where id = blog.id;
  - 액션아이템
    python 코드에서 mysql blog 테이블 select 후 update 해보기.(임의의 데이타로)

3. API 서버 - 조아라
  - DB 에서 데이타 조회 후 응답하는 API 서버 구축  
  - AWS instance 생성.
  - AWS DB 생성.
  - flask 사용
  - select * from blog where score = 1;
  - 액션아이템
    1. flask 로 hello world 응답주는 api 만들기.
    2. blog table 에서 데이타를 조회후 응답으로 주기.

4. 웹 개발 - 김재훈
  - API 서버 호출해서 회면에 보여주기
  - reactjs, 
  - javascript 
  - html
  - 액션아이템
    reactjs 로 블로그컨텐츠, 키워드들 보여주는 간단한 UI 화면 그려보기.



blog
- id
- url
- content
- image
- score (0/1)
- keywords
- ...
- created_date





