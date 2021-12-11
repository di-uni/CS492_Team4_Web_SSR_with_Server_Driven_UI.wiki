
# 술꾼도시여자들(WorkLaterDrinkNow) 공식영상
## Overview
<img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/overview.png>    

- "술꾼도시여자들 공식영상" 페이지는 Header와 body로 구성되어있다.   
- Keywords: 술꾼도시여자들  
- 사용한 Component: MoreVert  
   (*MoreVert Component 관련 내용은 [Reusable Components](https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/wiki/Reusable-Components)에서 확인할 수 있다.)  

## Page Detail
### Header
- 기본 헤더     
    : 페이지 제목과 카테고리, Morevert Component, 그리고 메뉴바 버튼('전체', '기본정보' 등)으로 구성되어있다.    

    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header.png> 
   

- 스크롤 이벤트 시의 헤더    
     : 스크롤 이벤트 발생 시 기본 헤더의 카테고리 정보와 Morevert 버튼이 hidden 처리된다.    

    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header_scrolled.png>    


- 전체화면 속 스크롤 이벤트 시의 헤더    
     : 스크롤 이벤트 시에도 헤더를 확인할 수 있도록 상단에 헤더가 고정되는 sticky 기능을 사용하였고, 스크롤 이벤트가 발생하면 일부 정보는 hidden 처리된 것을 확인할 수 있다.       
    <img width=500px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header_scrolled_fullscreen.png>    



### Body
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/body.png> 
   
- 동영상 썸네일 이미지와 동영상에 대한 정보(제목, 제공처, view 수, 업로드 날짜)로 구성되어있다.    

## Function
### 펼쳐보기, 접기 버튼 
버튼 클릭이벤트가 발생하면, 동영상 리스트의 양을 조절하는 기능을 가지고 있다.

- 펼쳐보기 버튼  
   <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/viewall.png>
    
- 접기 버튼    
   <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/fold.png>       

- 사용예시    
    <img height=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/viewall_fullscreen.png> <img height=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/fold_fullscreen.png>       
     기본 ( 4개의 동영상 리스트, '펼쳐보기' 버튼 ) - 펼쳐보기 버튼 클릭시 ( 8개의 동영상 리스트, '접기'로 버튼의 UI가 변경됨 ) 



## Mockdata
이번 프로젝트에서 사용한 술꾼도시여자들 페이지의 mockdata는 다음과 같다.
```
"basic": {
  "header": {
      "title": "술꾼도시여자들",
      "href": "https://m.tving.com/app/theme.tving?pocCode=POCD0600&themeSeq=109682&utm_source=portal&utm_medium=search&utm_campaign=WorkLaterDrinkNow&utm_content=eventpage",
      "category": "웹드라마",
      "tablist": ["전체", "기본정보", "등장인물", "공식영상", "함께 볼만한 웹드라마"],
      "categoryURL": "https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blFB&x_csa=%7B%22pkid%22%3A%22356%22%7D&qvt=0&query=%EC%9B%B9%EB%93%9C%EB%9D%BC%EB%A7%88",
      "tablisthref": [url_for_전체, url_for_기본정보, url_for_등장인물, url_for_함께_볼만한_웹드라마]
  },
  "videos": {
      "showMore": "https://tv.naver.com/v/22495407/list/739104",
      "videoData": [
          {
              "title": "[술꾼도시여자들] 🍺술도녀 보내기 아쉬운 분들을 위한 역대급 분량 하드털이 메이킹",
              "publisher": "네이버TV",
              "viewCount": "4,534",
              "date": "2021.11.30.",
              "videoURL": "https://tv.naver.com/v/23826103",
              "videoLength": "24:36",
              "thumbImg": "https://search.pstatic.net/common?type=f&size=327x180&quality=75&direct=true&src=https%3A%2F%2Fphinf.pstatic.net%2Ftvcast%2F20211130_183%2FagfL7_1638280758457AMaev_JPEG%2F1638280716455.jpg"
          },
          ...
      ]
  }
}
```

아래는 술꾼도시여자들 페이지를 구성하는 데이터에 대한 설명이다.
```
- mock data for WorkLaterDrinkNow
    - header : json(for basic header)
        - title : string(title of drama)
        - href: string(link of drama information)
        - category: string(category of drama)
        - tablist: array of string(for WorkLaterDrinkNow page header tab button), tablist and tablisthref should match 1:1.
        - categoryURL: string(link of category of drama)
        - tablisthref: array of string(for WorkLaterDrinkNow page header tab button link), tablist and tablisthref should match 1:1.
    - videos : json(for drama videos)
        - showMore : string(link for more content)
        - videoData : array of json(for video post component)
            - title: string(title of video post)
            - publisher: string(publisher of video post)
            - viewCount: string(view count of video post)
            - date: string(created date of video post)
            - videoURL: string(link for video post)
            - videoLength: string(length of video)
            - thumbImg: string(thumbnail image of video post)
```
