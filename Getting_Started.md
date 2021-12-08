## How to run project
### Install
```
$ git clone https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI.git
$ cd CS492_Team4_Web_SSR_with_Server_Driven_UI
```
Clone the project and install all packages required for this project   

### Run web server
```
$ cd web_server
$ npm install 
$ npm run web
```
### Run db server
```
$ cd ..
$ cd db_server
$ npm install 
$ npm run json
```

### Run render server (Dev)
```
$ cd ..
$ cd render_server
$ npm install 
$ npm run dev
```
Runs the project in the development mode.   

### Run render server (Build)
```
(in render_server directory)
$ npm run build
$ npm run start
```
Runs the project after build.

### Run web server
```
$ cd web_server
$ npm run web
```
Open https://localhost:4000 to view it in the browser.

### View option

1. keyword 선택      
본 프로젝트에서 구현된 키워드는 `불국사`, `파리`, `술꾼도시여자들` 총 3가지이다.  
키워드를 선택해서 해당 키워드와 관련된 페이지를 보기 위해선 두 가지 방법이 있는데, 하나는 페이지 상단의 select box를 이용하는 것이다. 
<img height=400px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/keyword_select_box.png>
Select box에서 원하는 키워드를 클릭한 후 'LINK' 버튼을 누르면 된다.

다른 방법은 url 뒤에 id를 key로 하는 query string을 추가하는 것이다.   
```
?id={keyword}
Default : Bulguksa
Possible(only one id) : ex) ?id=Bulguksa, ?id=Paris, ?id=WorkLaterDrinkNow
Impossible : Other keywords
```

    (불국사)  ```http://localhost:4000/?id=Bulguksa```     
    (파리)   ```http://localhost:4000/?id=Paris```    
    (술꾼도시여자들) ```http://localhost:4000/?id=WorkLaterDrinkNow```  

2. view 선택   
    view 옵션은 url 뒤에 views를 key로 하는 query string을 추가함으로써 선택할 수 있다.   
```
views[]={view_type}
Default : all
Possible(multiple views) : ex) views[]=review, views[]=influencer&views[]=photo
Impossible : Nothing(But not loaded)
```
    ```http://localhost:4000/?id=Paris&views[]=influencer&views[]=review ```   
    위 경우 파리 키워드에 관한 인플루언서 페이지와 VIEW 페이지를 (query string 순서에 맞게) 순서대로 확인할 수 있다.

    구현된 page들의 종류는 아래와 같다. (각 page에 대한 자세한 사항은 WIKI 참고)
    - 인플루언서 / query string value: *influencer*
    - VIEW / query string value: *review*   
    - 뉴스 / *news*   
    - wiki / *wiki*
    - 이미지 / *photo*
    - 키워드에 따라 달라지는 고유 페이지 / *basic*