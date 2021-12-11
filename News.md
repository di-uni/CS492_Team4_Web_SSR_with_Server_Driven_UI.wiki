## Overview

<img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/overview.png>   

- "뉴스" 페이지는 header와 body로 구성되어있다.   
- 확인 가능한 Keywords: 불국사, 파리, 술꾼도시여자들  
- 사용한 Component: PostCard, MoreVert, DateConvertor, MoreContent  
   (*각 Component의 관련 내용은 [Reusable Components](https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/wiki/Reusable-Components)에서 확인할 수 있다.)  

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
관련도순 버튼을 클릭하면 뉴스 포스트의 순서를 관련도와 관련된 값('relation' key의 value)이 높은 순서대로 정렬하여 렌더링하고, 최신순 버튼을 클릭하면 'date' key의 value인 milliseconds 값이 높은 순서대로 정렬하여 렌더링한다.   

- 관련도순인 경우  /  최신순인 경우    
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news.png>
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news_sort_lastest.png>    

  
## Mockdata
이번 프로젝트에서 사용한 News 페이지의 mockdata는 다음과 같다.
```
"news": {
  "news_posts": [
      { 
          "publisherURL": "https://media.naver.com/press/031",
          "publisherImgURL": "https://search.pstatic.net/common/?src=https%3A%2F%2Fmimgnews.pstatic.net%2Fimage%2Fupload%2Foffice_logo%2F031%2F2020%2F11%2F27%2Flogo_031_18_20201127143830.jpg&type=f54_54&expire=24&refresh=true",
          "publisher": "아이뉴스24",
          "date": "1638597660000",
          "postURL": "https://n.news.naver.com/article/031/0000640420",
          "title": "“저세상 텐션“ 술꾼도시여자들…역대급 인기 사그라들 줄 모른다",
          "contents": "'술꾼'과 '도시 여자'란 신선한 단어의 조합이 이목을 끌고, 친구와 소소한 술 한잔에 담긴 여자들의 우애 그리고 걸판지게 내뱉는 대사들에 요즘 말로 '가슴이 웅장'해진다.'술도녀'는 1화를 무료 공개하는 파격적인 공개 방식을 택했다. 앞서 티빙은 킬러 콘텐츠였던 환승연애 1화를 유튜브에 무료로 공개하기도 했다. 아울러 몰아보기를 할 수 있도록 한 주에 2회씩 공개하고, 길이를 40분 안팎으로 제작해 숏폼 콘텐츠에 익숙한 MZ(밀레니얼+Z)세대를 공략했다.",
          "contentsImgURL": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F031%2F2021%2F12%2F04%2F640420.jpg&type=ofullfill174_174&expire=2&refresh=true",
          "relation": "0.9"
      },
      ...
  ],
  "news_more": "https://m.search.naver.com/search.naver?where=m_news&sm=mtb_nmr&query=%EC%88%A0%EA%BE%BC%EB%8F%84%EC%8B%9C%EC%97%AC%EC%9E%90%EB%93%A4&sort=0&nso=so:r,p:all" 
}
```

아래는 뉴스 페이지를 구성하는 데이터에 대한 설명이다.
```
- mock data for news
    - news_posts : array of json(for news post card component)
        - publisherURL : string(link of publisher which provide the post)
        - publisherImgURL: string(thumbnail image of publisher)
        - publisher: string(name of publisher of the post)
        - date: string(created date of post)
        - postURL: string(for post card body link)
        - title: string(for post card header title text)
        - contents: string(for post card body text)
        - contentsImgURL: string(link for post image)
        - relation: string(relation of keyword)
    - news_more : string(for more content)
```