프로젝트의 완성도를 높이고 과제 평가 항목 중 하나인 네이버 api 연동 기능을 충족시키기 위해  
실제 네이버에서는 제공하고 있지 않지만, 우리 프로젝트에서 추가된 기능들을 정리하였다.

### 불국사 고유페이지 헤더 
- 실제 네이버에서는 '전체'가 기본값으로, 각 메뉴를 클릭하면 새로운 페이지로 연결된다. 
- 우리 프로젝트에서는 상태관리를 이용하여 각 메뉴 버튼에 redirection 없이 상태값을 이용해서 렌더링하는 기능을 추가하였다. 
- 헤더 속 메뉴바 버튼의 상태값(darkBtn)을 통해, 고유 페이지의 구성방식이 달라진다.
- 특정 메뉴바 버튼을 눌렀을 때(예-공식영상), darkBtn 값이 해당 버튼의 값으로 변하면서 해당 버튼에 해당하는 컴포넌트를 렌더링한다.
- 또한 메뉴바 버튼을 눌렀을 때, 선택한 버튼 영역의 색이 어둡게 바뀐다.    
    
    <img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/work_later_drink_now/header.png> 

### 뉴스의 sorting 기능
- 실제 네이버에서는 '관련도순'이 기본값으로, '최신순'을 클릭하면 새로운 페이지로 연결된다. 
- 우리 프로젝트에서는 상태관리를 이용하여 '관련도순', '최신순' 버튼에 정렬 기능을 추가하였다. 
- sortRelated 변수의 상태값이 true/false인지에 따라 뉴스 포스트의 정렬을 다르게 렌더링한다.
- '관련도순' 텍스트 버튼을 클릭하면 sortRelated의 상태값을 true로, '최신순' 텍스트 버튼을 클릭하면 sortRelated의 상태값을 false로 설정한다.
- sortRelated의 상태값이 true일시 뉴스 포스트의 순서를 관련도와 관련된 값이 높은 순서대로 정렬하여 렌더링하고, false일시 date값인 milliseconds 값이 높은 순서대로 정렬하여 렌더링한다.
- 아래는 예시이다. 
- "술꾼도시여자들" 키워드에 관한 뉴스에서 관련도순인 경우  /  최신순인 경우    
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news.png>
<img width=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news_sort_lastest.png>    

  

### Morevert 버튼 속 공유하기 기능
- 실제 네이버에서는 존재하지 않는 기능이지만 네이버 api 연동 기능을 충족시키기 위해 해당 기능을 추가하였다.
- Morevert 버튼 클릭 시 '공유하기', 'Keep에 저장', 'Keep에 바로가기' 메뉴 버튼이 나타나는데, 이 때 '공유하기' 버튼을 누르면 [Naver 공유하기 api](https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/wiki/Naver-공유하기-api)를 연동한 공유하기 창이 나타난다.   
    
     <img width=500px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/share.png>  
