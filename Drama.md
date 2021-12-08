
# 술꾼도시여자들 공식영상
## Overview
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/overview.png>    

- "술꾼도시여자들 공식영상" 페이지는 Header와 body로 구성되어있다.   
- Keywords: 술꾼도시여자들  
- 사용한 Component: MoreVert(해당 부분 링크 연결)

## Page Detail
### Header
- 기본 헤더     
    : 페이지 제목과 카테고리, Morevert Component, 그리고 메뉴바 버튼('전체', '기본정보' 등)으로 구성되어있다.    

    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header.png> 
   

- 스크롤 이벤트 시의 헤더    
     : 스크롤 이벤트 발생 시 기본 헤더의 카테고리 정보와 Morevert Component가 hidden 처리된다.    

    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header_scrolled.png>    


- 전체화면 속 스크롤 이벤트 시의 헤더    
     : 스크롤 이벤트 시에도 헤더를 확인할 수 있도록 sticky 기능을 사용하였고, 스크롤 이벤트가 발생하면 일부 정보는 hidden 처리된 것을 확인할 수 있다.       
    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header_scrolled_fullscreen.png>    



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
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/viewall_fullscreen.png>    
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/viewall_fullscreen2.png>    
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/fold_fullscreen.png>    
     기본 ( 4개의 동영상 리스트 ) - 펼쳐보기 버튼 클릭시 ( 8개의 동영상 리스트 ) - 접기 버튼 클릭시 ( 4개의 동영상 리스트 )


## Mockdata
