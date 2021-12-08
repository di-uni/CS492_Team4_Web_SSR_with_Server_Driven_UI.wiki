공식문서: https://developers.naver.com/docs/share/navershare/


네이버 공유하기 api를 활용하여 관련 링크를 네이버 블로그 또는 카페에 공유할 수 있다.

네이버 공유하기 api를 호출하는 함수인 ```shareNaverLink(url, title)```은 다음과 같다. 

```
function shareNaverLink(url, title) { 
    var encodeUrl = encodeURIComponent( url ); 
    var encodeTitle = encodeURIComponent( title );
    var link = `https://share.naver.com/web/shareView.nhn?url=${encodeUrl}&title=${encodeTitle}`; 
    
    if (typeof window !== "undefined") {
        // browser code
        window.open( link, 'share', 'width=500, height=500' ); 
    }
}
```
공식 문서에 명시되어 있듯이 공유할 URL과 title을 미리 인코딩해주었고, 500x500 사이즈의 새로운 창을 띄워 팝업창과 같은 형태로 공유하기 기능을 제공한다.

본 프로젝트에서는 
Morevert 버튼의 '공유하기' 메뉴를 클릭시 해당 함수를 호출하도록 설정하였다.
```
<MorevertMenuItem props = {{
     "onClick": () => {
         shareNaverLink( url, `[공유] ${title}` )
         },
     "text": "공유하기",
     "icon": icon
}}/>
```

사용예시는 아래와 같다.   

<img width=600px src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/morevert/share.png> 