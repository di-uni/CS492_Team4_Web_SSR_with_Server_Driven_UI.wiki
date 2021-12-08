### MoreVert
<img height=50px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/icon.png>  

- Morevert button은 ... button에 해당하는 아이콘 버튼으로 공유하기, keep 관련 기능을 가진 컴포넌트다.  
- PostCard, Basic 페이지 등에서 사용된다.

    <img height=100px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/morevert_in_postcard.png> <img height=100px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/morevert_active_in_postcard.png>   
    inactive 상태의 버튼 (좌)  /  active 상태의 버튼 (우)
  
- 다음과 같은 3가지 기능을 가지고 있다.    

    - '공유하기' 기능  - 네이버 api 사용하여 관련 링크를 네이버 블로그 또는 카페에 공유하기     

       <img width=500px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/share.png>    
    - 'keep에 저장' 기능  - 클릭시 '저장된 문서입니다.' 로 메뉴 버튼 UI 변경     

       <img width=500px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/keep.png>    
    - 'keep 바로가기' 기능 - 클릭시 Naver Keep 페이지 ( https://keep.naver.com ) 으로 연결

----
### PostCard
- View의 Basic, News, Wiki 페이지에서 사용되고, 사용되는 페이지마다 조금씩 다른 UI를 return한다.   
      <img width=100px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/postcard_view.png>    
    (View의 Basic 속 PostCard)     

    <img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/news/body.png>
      (News 속 PostCard)      

    <img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/morevert_in_postcard.png>    
     (Wiki 속 PostCard)     

- Post publisher 정보를 나타내는 header와 post contents로 구성된다.
- Header에는 작성자, 작성자와 관련된 이미지, 작성날짜, post 제목 등이 있다.
- 날짜는 DateConvertor function을 이용해 millisecond 값을 적절한 string으로 변환한다.
- contents에는 post content와 그와 관련된 이미지, 부가 정보 등이 있다.

----
### DateConvertor
millisecond를 특정 규칙에 맞게 string으로 변환해주는 함수이다.   
현재 날짜와 input으로 받은 millisecond의 차이가 일주일이 되지 않으면 'n일 전'으로, 차이가 만 하루가 되지 않으면 'n시간 전',    
이외의 경우에는 'YYYY.MM.DD.'의 형태인 string 값으로 반환한다.
```javascript
function DateConvertor(str_postDate) {
    const now = new Date()
    var postDate = new Date(parseInt(str_postDate))
    var dateText = ""
    var dateDiff = Math.floor((now.getTime()-postDate.getTime())/(1000*3600*24))
    if (dateDiff == 0) {  // 현재 날짜와의 차이가 하루 미만인 경우
        var hourDiff = Math.floor((now.getTime()-postDate.getTime())/(1000*3600))
        dateText = hourDiff + "시간 전"
    } else if (dateDiff < 8) {  // 현재 날짜와의 차이가 일주일 미만인 경우
        dateText = dateDiff + "일 전"
    } else {  // 그 외의. 경우
        dateText = dateFormat(postDate)
    }
    return dateText
}
```


----
### MoreContent
<img width="801" alt="스크린샷 2021-12-07 오후 9 10 09" src="https://user-images.githubusercontent.com/41234227/145026688-fb04ec95-db89-4a6e-8176-da2db9e5ee79.png">

- 대부분의 화면(인플루언서, VIEW, 위키, 뉴스, 이미지)에서 더보기로 이동하는 항목이 있는데, 이를 컴포넌트화 하여 재사용성을 높였다.
- props를 통해 더보기 앞에 넣을 텍스트와 이동할 링크를 받아온다.

----
### ImageScroll
- View Basic (In PostCard component)
<img width="661" alt="스크린샷 2021-12-08 오후 3 55 49" src="https://user-images.githubusercontent.com/41234227/145162686-e40de01b-0a56-4bef-a1a7-981b642c3531.png">

- View Timeline (In ViewCardTimeline component)
<img width="659" alt="스크린샷 2021-12-08 오후 3 56 12" src="https://user-images.githubusercontent.com/41234227/145162728-7095e87e-b878-4d45-8d48-329cf9f9c378.png">

- View Influencer (In Influencer component)
<img width="662" alt="스크린샷 2021-12-08 오후 3 56 38" src="https://user-images.githubusercontent.com/41234227/145162770-a510d391-1979-45a0-a208-c9bdb78bf68c.png">

- 위와 같이 3개의 화면에서 각각 다르게 쓰일 수 있다. 
- 모두 css가 달라서 코드 중복을 줄이기 위해 classnames라는 모듈을 활용해서 구현하였다. 

----
### GrayboxLink 
- View Basic (In PostCard component)
<img width="768" alt="스크린샷 2021-12-07 오후 9 15 19" src="https://user-images.githubusercontent.com/41234227/145027326-3f082500-faef-45ef-9825-c245add7d3d3.png">

- Influencer 
<img width="771" alt="스크린샷 2021-12-07 오후 9 13 41" src="https://user-images.githubusercontent.com/41234227/145027127-a79b0b19-218b-4bc9-ad7a-3da9b94cafd9.png">

- 위와 같이 2개의 화면에서 각각 다르게 쓰일 수 있다. 
- VIEW basic을 위해서는 태그에 들어갈 텍스트를 props로 받고, Influencer를 위해서는 몇개의 더보기가 있는지 숫자를 props로 받는다. 

----
### LinkArea

<img width="650" alt="스크린샷 2021-12-08 오후 4 09 44" src="https://user-images.githubusercontent.com/41234227/145164344-c04f6b93-2a23-4ab0-b18a-cea6320bf6be.png">

- 위와 같이 해당 포스트의 작성자가 작성한 다른 글들을 추가로 보여준다.
- VIEW basic(PostCard)와 VIEW timeline(ViewCardTimeline)에서 활용된다.

----
### TagArea

<img width="659" alt="스크린샷 2021-12-08 오후 4 10 07" src="https://user-images.githubusercontent.com/41234227/145164395-b5ab90f9-caa6-48da-97f5-dc81ced22717.png">

- 위와 같이 해당 포스트와 연계된 태그들을 보여주고, 이를 누르면 관련 링크로 이동한다.
- VIEW basic(PostCard)와 VIEW multimedia(ViewCardMultimedia)에서 활용된다.

----
### Bulguksa
- Library 재사용을 통해 두 페이지에서 반복되는 요소들을 최소한의 코드로 구현했습니다.
#### Middletitlle
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-5-1.png>
<br>
<br>


#### Datailinfo
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-5-2.png>
<br>
<br>


#### Textexpand
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-5-3.png>
<br>
<br>


#### Buttonarea
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-5-4.png>
<br>
<br>