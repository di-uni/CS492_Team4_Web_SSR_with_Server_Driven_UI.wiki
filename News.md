## Overview

<img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/overview.png>   

- "뉴스" 페이지는 header와 body로 구성되어있다.   
- 확인 가능한 Keywords: 불국사, 파리, 술꾼도시여자들  
- 사용한 Component: PostCard(해당 부분 링크 연결), MoreVert(해당 부분 링크 연결), MoreContent(해당 부분 링크 연결)  

## Page Detail
### Header
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/header.png>   
 
- 좌측에는 페이지 제목이, 우측에는 정렬 기능을 수행하는 버튼들-'관련도순', '최신순'-로 구성되어있다.

### Body
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/body.png>    

- PostCard Component를 이용하였다.
- MoreVert Component는 PostCard Component 내에 자리한다.
- 뉴스 발행처 정보(발행처 이름, 썸네일, 링크, 발행일)와 뉴스 컨텐츠 정보(기사 제목, 내용, 링크, 썸네일)로 구성되어 있다.

### MoreContent (뉴스 더보기)
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/morecontent.png>    

- 버튼 클릭 이벤트 발생시 더 많은 뉴스를 확인할 수 있는 링크로 이동한다.

## Function
### sorting
Header에 있는 관련도순, 최신순 버튼 클릭이벤트가 발생하면, 해당 순서에 맞게 컴포넌트를 재정렬한다.   
- 관련도순인 경우  /  최신순인 경우.    
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news.png>
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news_sort_lastest.png>    

  
## Mockdata
