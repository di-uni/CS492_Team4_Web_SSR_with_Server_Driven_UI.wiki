# Overview
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-2.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-0.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-0.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-1.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-4-0.png>
<br>
<br>


# Mock data
```
{
            "header": {
                "title": "경주 불국사",
                "href": "https://m.terms.naver.com/entry.naver?docId=1104868&cid=40942&categoryId=33380",
                "category": ["문화재", ...],
                "tablist": ["전체", ...],
                "tablisthref": ["https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blZH&x_csa=%7B%22pkid%22%3A648%7D&pkid=648&os=19371944&x_nqx=%7B%22theme%22%3A%22culturalassets%22%2C%22pkid%22%3A%22648%22%2C%22os%22%3A%2219371944%22%7D&qvt=0&query=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC", ...]
            },
            "first_card": {
                "relimg": {
                    "imgs": ["/images/Bulguksa/basic/1/1.jpg", ...],
                    "hrefs": ["https://m.terms.naver.com/imageDetail.naver?docId=1104868&imageUrl=https%3A%2F%2Fdbscthumb-phinf.pstatic.net%2F2765_000_361%2F20200109065040326_XPT7GLZUJ.gif%2F79773_0.gif%3Ftype%3Dm4500_4500_fst%26wm%3DN&cid=40942&categoryId=33380", ...],
                    "ratios": [1.3269, ...],
                    "ahref": "https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blZH&x_csa=%7B%22pkid%22%3A648%7D&pkid=648&os=19371944&x_nqx=%7B%22theme%22%3A%22culturalassets%22%2C%22pkid%22%3A%22648%22%2C%22os%22%3A%2219371944%22%7D&qvt=0&query=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC%20%ED%8F%AC%ED%86%A0"
                },
                "middletitle": {
                    "text": "기본정보",
                    "href": "https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blZH&x_csa=%7B%22isOpen%22%3Atrue%2C%22pkid%22%3A648%7D&pkid=648&os=19371944&x_nqx=%7B%22theme%22%3A%22culturalassets%22%2C%22pkid%22%3A%22648%22%2C%22os%22%3A%2219371944%22%7D&qvt=0&query=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC%20%EA%B8%B0%EB%B3%B8%EC%A0%95%EB%B3%B4"
                },
                "detailinfo": [["지정종목", "사적"], ...],
                "textexpand": "경북 경주시 진현동 토함산 기슭에 있는 신라시대 절. 사적이다.",
                "buttonarea": {
                    "mapURL": "http://map.naver.com?title=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC&y=35.7862812&x=129.3298991",
                    "shareURL": "https://m.terms.naver.com/entry.naver?docId=1104868&cid=40942&categoryId=33380",
                    "title": "경주 불국사"
                },
                "video": {
                    "img": "/images/Bulguksa/basic/3/1.jpg",
                    "href": "https://tv.naver.com/v/11478389",
                    "time": "02:26"
                }
            },
            "second_card_whole": {
                "middletitle": {"text": "주변 문화재", "href": "https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blZH&x_csa=%7B%22isOpen%22%3Atrue%2C%22pkid%22%3A648%7D&pkid=648&os=19371944&x_nqx=%7B%22theme%22%3A%22culturalassets%22%2C%22pkid%22%3A%22648%22%2C%22os%22%3A%2219371944%22%7D&qvt=0&query=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC%20%EC%A3%BC%EB%B3%80%20%EB%AC%B8%ED%99%94%EC%9E%AC"},
                "scrollbox": [
                    {
                        "thumb": "/images/Bulguksa/basic/2/1.jpg",
                        "href": "https://m.search.naver.com/search.naver?where=m&sm=mtb_etc&mra=blZH&x_csa=%7B%22pkid%22%3A648%7D&pkid=648&os=19371948&x_nqx=%7B%22theme%22%3A%22culturalassets%22%2C%22pkid%22%3A%22648%22%2C%22os%22%3A%2219371948%22%7D&qvt=0&query=%EA%B2%BD%EC%A3%BC%20%EB%B6%88%EA%B5%AD%EC%82%AC%20%EC%82%AC%EB%A6%AC%ED%83%91",
                        "name": "경주 불국사 사리탑",
                        "subtext": "두산백과"
                    }, ...
                ]
            },
            "second_card_basic": {
                "text": "설명",
                "description": "경북 경주시 진현동 토함산 기슭에 있는 신라시대 절. 사적이다.대한불교조계종 11교구본사(敎區本寺)의 하나로 그 경내(境內)는 2009년 12월 21일에 사적 제502호로 지정되었으며 1995년 세계문화유산목록에 등록되었다. 불국사 창건에 대하여는 두 가지 설이 전한다. 그 중 하나는 《불국사고금창기(佛國寺古今創記)》로, 여기에 보면 528년(신라 법흥왕 15) 법흥왕의 어머니 영제부인(迎帝夫人)의 발원(發願)으로 불국사를 창건하여 574년 진흥왕(眞興王)의 어머니인 지소부인(只召夫人)이 절을 크게 중건하면서 비로자나불(毘盧遮那佛)과 아미타불(阿彌陀佛)을 주조하게 하여 봉안하였고, 670년(문무왕 10)에는 무설전(無說殿)을 새로 지어 《화엄경(華嚴經)》을 강설(講說)하였고, 그 후 751년(경덕왕 10)에",
                "dict_more": "https://m.terms.naver.com/entry.naver?docId=1104868&cid=40942&categoryId=33380" 
            },
            "third_card_basic": {
                "text": "부가정보",
                "detailinfo": [["참조항목", ["가람배치", ...], ["https://m.terms.naver.com/entry.naver?docId=1054464&cid=40942&categoryId=33076", ...]], ...]
            }
        }
```
```
- mock data for keyword Bulguksa
    - keyword : string(to check basic data keyword)
    - basic : json(for bulguksa page components(three pages))
        - header : json(for bulguksa page header component)
            - title: string(for bulguksa page header title)
            - href: string(for bulguksa page header link)
            - category: string(for bulguksa page header sub title)
            - tablist: array of string(for bulguksa page header tab button), tablist and tablisthref should match 1:1.
            - tablisthref: array of string(for bulguksa page header tab button link), tablist and tablisthref should match 1:1.
        - first_card : json(for bulguksa first view of all page)
            - relimg: json(for bulguksa first&third page image scroll)
                - imgs: array of string(image source), imgs, hrefs and ratios should match 1:1.
                - hrefs: array of string(image link for third page), imgs, hrefs and ratios should match 1:1.
                - ratios: array of number(image width/height ration), imgs, hrefs and ratios should match 1:1.
                - ahref: array of string(image link for first page)
            - middletitle: json(for bulguksa first page title)
                - text: string(title)
                - href: string(link)
            - detailinfo: array of 0. string(title) and 1. string or array of string(body) and 2. undefined or array of string(link)
            - textexpand: string(for bulguksa first page desciprtion)
            - buttonarea: json(for bulguksa first&second page button)
                - mapURL: string(map button link)
                - shareURL: string(share button link)
                - title: string(map button title)
            - video: json(for bulguksa second page image)
                - img: string(image source)
                - href: string(image link)
                - time: string(time thumbnail)
        - second_card_whole : json(for bulguksa second view of first page)
            - middletitle: json(for bulguksa first page title)
                - text: string(title)
                - href: string(link)
            - scrollbox: array of json(for bulguksa firs page image scroll)
                - thumb: string(image source)
                - href: string(link)
                - name: string(title)
                - subtext: string(sub title)
        - second_card_basic : json(for bulguksa second view of second page)
            - text: string(for bulguksa second page title)
            - description: string(for bulguksa second page description)
            - dict_more: string(for bulguksa second page more content)
        - third_card_basic : json(for bulguksa third view of second page)
            - text: string(for bulguksa second page title)
            - detailinfo: array of 0. string(title) and 1. array of string(body) and 2. array of string(link)
```

# Page Details

## header
- header는 모든 페이지마다 존재하며, sticky 속성을 가진다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-2.png>
<br>
<br>


- header의 button을 클릭 시 원본은 해당 페이지로 링크가 걸려있으나, page component를 변경하는 방식으로 구현했다.(hook을 사용하기 위해서 변경)
## 첫 번째 페이지
- 불국사의 사진들, 기본 정보와 주변 문화재를 보여준다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-0.png>
<br>
<br>


- 불국사의 사진들과 주변 문화재의 경우 보이지 않는 스크롤을 사용했으며 각 항목마다 포토 페이지로 링크가 걸려있다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-4.png>
<br>
<br>


- 불국사의 사진들의 경우 전체 사진의 수를 스크롤 우측 하단에 표시한다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-3.png>
<br>
<br>


- 버튼을 클릭 시 각각 지도, 공유하기와 연동되며, 이 중 공유하기를 구현했다.(Naver API 사용하기 위해서)
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-1.png>
<br>
<br>


## 두 번째 페이지
- 비디오, 기본 정보, 설명, 부가정보를 보여준다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-0.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-1.png>
<br>
<br>


- 비디오의 경우 재생이 되지 않으며, 재생 시간을 우측 하단에 표시하고, 누르면 해당 페이지로 링크된다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-2.png>
<br>
<br>


- 버튼을 클릭 시 각각 지도, 공유하기와 연동되며, 이 중 고유하기를 구현했다.(Naver API 사용하기 위해서)
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-2-1.png>
<br>
<br>


- 설명의 경우 더보기를 누르면 지식백과의 항목으로 링크된다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-3.png>
<br>
<br>


- 부가정보의 경우 각 항목마다 지식백과의 해당 항목으로 링크가 걸려있다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-3-4.png>
<br>
<br>


## 세 번째 페이지
- 사진들을 보여준다.
- 사진을 넣을 때 사진의 높이와 너비의 비율을 유지하고, 각 줄마다 같은 높이가 되며 가로를 꽉 채우도록 크기를 조절한다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-4-0.png>
<br>
<br>


- 기본으로 12개의 사진들을 보여주고 펼쳐보기를 누를 때마다 12개의 사진들을 추가하며, 접기를 누르면 12개의 사진만 남기고 나머지를 지운다.
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-4-1.png>
<img src=https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI/blob/develop/screenshots/S2-4-2.png>
<br>
<br>


# Event 처리:
## 펼쳐보기
- 펼쳐보기 버튼을 누르면 12개의 사진들을 추가로 보여줍니다.
- 모든 사진들이 보여진 상태이면 펼쳐보기 버튼은 접기 버튼으로 바뀝니다.
- 접기 버튼을 누르면 초기 상태(12개의 사진들)로 돌아갑니다.

## Header
- 불국사의 세 페이지(전체, 기본정보, 포토)의 경우 해당 버튼을 클릭 시 기존의 view가 사라지고 해당 view가 새롭게 나타납니다.
- 나머지 두 페이지의 경우 원본과 동일하게 해당 페이지로 이동합니다.
- sticky한 헤더는 화면이 움직이면 불국사 고유 UI 페이지 범위 안에서 따라서 움직입니다.

# 상태 관리
## Header
- 버튼 클릭시 상태값이 바뀌면서(0~2) 해당 페이지로 view를 전환합니다.

## 펼쳐보기
- 펼쳐보기 버튼 클릭시 상태값이 바뀌면서(+1) 사진을 추가로 보여줍니다.
- 접기 버튼 클릭시 상태값이 바뀌면서(1) 초기 상태로 돌아갑니다.