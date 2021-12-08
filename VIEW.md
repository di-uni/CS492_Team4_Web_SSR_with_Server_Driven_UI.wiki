view 화면

Introduction - This page
Getting Started
Structure
Mock data
Pages
Reusable Components
Naver 공유하기 api

# Mock data
## 이미지

<img width="770" alt="스크린샷 2021-12-07 오후 9 38 50" src="https://user-images.githubusercontent.com/41234227/145030551-02106331-2160-4e15-8da6-ba3bdc3b0ebd.png">

<br>
<br>

```
{"photo": {
    "tags": [ 
        {
            "tag_name": "프랑스"
            "tag_image_url": "url1"
            "tagURL": "url"
        },
        {
            "tag_name": "국기"
            "tag_image_url": "url2"
            "tagURL": "url_"
        }
    ],
    "images": [
        {"img_path": "url1"
         "img_url": "link"},
         {"img_path": "url1"
         "img_url": "link"},
        ...
        ],
    "image_more": "url_more_images"                       
    }
}
```
- photo: 이미지 페이지 json data for each keywords
    - tags: json(list of tags to click)
        - tag_name: string(name of the tag)
        - tag_image_url: string(little photo loading path comes with tag_name)
        - tagURL: string(When you click each tags, you will move to tagURL link)
    - images: json(9 images listed in grid view)
        - img_path: (path for loading image)
        - img_url: (links when you click image)
    - image_more: string(link for '이미지 더보기') 

<br>

## VIEW
<img width="767" alt="스크린샷 2021-12-08 오전 12 02 02" src="https://user-images.githubusercontent.com/41234227/145053370-d121a053-d91f-46d7-b883-5e8aa4054ee3.png">
<br>
<br>

```
"review": {
    "tags": [
        {
            "tag_name": "전체"
        },
        {
            "tag_name": "카페글"
        },
        {
            "tag_name": "날씨"
        },
        ...
      ],
    "view_posts": [
        { 
            "publisherURL": "https://m.blog.naver.com/amy201427",
            "publisherImgURL": "/images/view/blog_logo2.jpeg",
            "publisher": "Chez Amy (·ㅅ·)♥",
            "date": "1637341500000",
            "postURL": "https://m.blog.naver.com/amy201427/222573481510",
            "title": "파리 블랙프라이데이에 낚인 라발레빌리지 아울렛 feat. FURLA 백팩",
            "contents": "파리 블랙프라이데이에 낚인 라발레빌리지 아울렛 feat. FURLA 백팩 작년에 이어 올해도 어김없이 파리 블랙프라이데이가 돌아왔음 :) 작년과 다르게 올해는 위드코로나로 관광객들이...",
            "contentsImgURL": ["/images/view/blog_img2.png"],
            "imgNum": 99,
            "relation": "",
            "tags": [
                {"tag_name": "파리블랙프라이데이",
                "tagURL":"https://m.search.naver.com/search.naver?where=m_view&sm=mtb_viw.all&query=%ED%8C%8C%EB%A6%AC%EB%B8%94%EB%9E%99%ED%94%84%EB%9D%BC%EC%9D%B4%EB%8D%B0%EC%9D%B4"
                },
                {"tag_name": "파리라발레빌리지",
                "tagURL":"https://m.search.naver.com/search.naver?where=m_view&sm=mtb_viw.all&query=%ED%8C%8C%EB%A6%AC%EB%9D%BC%EB%B0%9C%EB%A0%88%EB%B9%8C%EB%A6%AC%EC%A7%80"
                },
                ...
            ],
            "more_links": [
                {"link_name": "초겨울보다 늦가을이란 말이 어울리는 11월의 파리(#11월파리 #파리11월)",
                "link_url": "https://m.blog.naver.com/amy201427/222563620200"
                },
                {"link_name": "최근에 간 프랑스 파리 카페 & 레스토랑(#프랑스카페 #파리카페)",
                "link_url": "https://m.blog.naver.com/amy201427/222541103184"
                },
                ...
            ]
        }, 
        ...
    ],
    "view_cafe_posts": [
        { 
            "publisherURL": "https://m.cafe.naver.com/hotellife",
            "publisherImgURL": "/images/view/cafe_logo1.jpeg",
            "publisher": "[스사사] 스마트컨슈머들의 호텔/항공/VIP카드/여행 이야기",
            "date": "1637633760000",
            "postURL": "https://m.cafe.naver.com/ca-fe/web/cafes/hotellife/articles/1670600?useCafeId=false&or=m.search.naver.com&query=%ED%8C%8C%EB%A6%AC%2B&buid=712b5797-94af-4d52-a529-496c8aaa867e&art=ZXh0ZXJuYWwtc2VydmljZS1uYXZlci1ldGMtZm9yLWNvbW1lbnQ.eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJjYWZlVHlwZSI6IkNBRkVfSUQiLCJhcnRpY2xlSWQiOjE2NzA2MDAsImlzc3VlZEF0IjoxNjM4MTg5NjU5Nzc3LCJjYWZlSWQiOjE4Nzg2NjA1fQ.xwM-_-5tjkufJtre78m7ltUW-jhxu1D9FPba35cvpfY",
            "title": "첫 숙소 Regina Paris + 파리야경",
            "contents": "정말 파리에 온 느낌이 물씬 나더라구라요! 사진 나갑니다 ㅎㅎ 밤에 도착한지라... 바로 파리의 밤을 즐기러 나가봅니다 휘비고~~~ 3년 전에도 파리에 왔었는데 그 때랑 정말 많이...",
            "contentsImgURL": ["/images/view/cafe_img1.png"
            ],
            "imgNum": 33,
            "relation": "",
            "tags": [
            ],
            "more_links": [
            ],
            "comments": [
                "저도 낮술 좋아합니다.. 파리에서 우아한 낮술 하고 싶어요",
                "와우... 신혼여행 축하드립니다~~ ㅎㅎㅎ 여행가고 싶어요",
                "넘 부러워요ㅠㅠ좋은시간 보내고 오세요!!",
                "거리 풍경 보면서 저 거리 풍경에 한국 간판을 달면 어떤 모습일까 상상해 봅니다. 우리나라도 간판 규정좀 만들어서 통일했으면 ㅠㅠ 신혼여행 축하드리고 좋은시간 보내세요~"
            ]
        },
        ...
    ],
    "view_weather_posts": [
        { 
            "publisherURL": "https://m.cafe.naver.com/hotellife",
            "publisherImgURL": "/images/view/blog_logo7.jpeg",
            "publisher": "민트콩의유럽",
            "date": "1637012600000",
            "postURL": "https://m.blog.naver.com/hoti7746/221766919550",
            "title": "4월 유럽여행 추천/ 날씨가 다했다! 파리여행 만족도 200% 벚꽃명소 알려드림♡",
            "contents": "파리 날씨! 지난 4월 파리여행 날씨 입니다 ! 기온이 약간 들쭉 날쭉? 하지만 4월 낮 최고기온은 25도~ 그리고 최저 기온은 낮 10도 입니다~ 평균 12~15도 정도 날씨~! 맑은 날은 한없이...",
            "contentsImgURL":[ "/images/view/w_img5.png"],
            "imgNum": 26,
            "relation": "",
            "tags": [
                {"tag_name": "파리",
                 "tagURL":"https://m.search.naver.com/search.naver?where=m_view&sm=mtb_viw.all&query=%ED%8C%8C%EB%A6%AC"
                },
                ...
            ],
            "more_links": [
                {"link_name":"유럽배낭여행/ 어머나?안덥? 파리8월날씨 &옷차림(ft.에펠뷰 파리맛집,미슐랭)(#파리맛집 #유럽배낭여행)",
                "link_url": "https://m.blog.naver.com/hoti7746/221826209737"},
                {"link_name":"9월 유럽여행 / 파리 날씨! 선선한 가을, 감성충 취향저격~(#9월유럽여행 #9월파리날씨)",
                "link_url": "https://m.blog.naver.com/hoti7746/221512275402"},
                ...
            ],
            "comments": [
            ],
            "gray_link": {"gray_tag":"파리여행", "link":"https://in.naver.com/hug387/challenge/keyword/111162005745792"}
        },
        ...
    ],
    "view_more": "https://m.search.naver.com/search.naver?where=m_view&sm=mtb_nrm&query=%ED%8C%8C%EB%A6%AC&mode=normal&nso=" 
}
```
- 참고사항: 경주 불국사, 파리 키워드에 대하여 "전체", "카페", "날씨" 3가지 태그에 한해서 구현했습니다.

- review: VIEW 페이지 json data for each keywords
    - tags: tags are for list of tags to click.
        - tag_name: name of the tag. If you click the tag, the contents of VIEW page will be changed according to it.
    - view_posts, view_cafe_posts, view_weather_posts: json(for each posts in VIEW section with tag "전체", "카페", "날씨")
        - publisherURL: string(for post card header link)
        - publisherImgURL: string(for post card header thumbnail image)
        - date: string(created date of post)
        - postURL: string(for post card body link)
        - title: string(for post card header title text)
        - contents: string(for post card body text)
        - contentsImgURL: string(link for post image)
        - imgNum: integer(number of images)
        - relation: string(not used)
        - tags: json(for gray box tags in each posts)
            - tag_name: string(name for each tags)
            - tagURL: string(link for each tags)
        - more_links: json(for more posts of this publisher)
            - link_name: string(name of the post)
            - link_url: string(link for each posts)
        - comments: array of strings(for comments in cafe posts)
        - gray_link: json(for GrayBoxLink of each posts) 
            - gray_tag: string(text for hashtag)
            - link: string(link for graybox posts)
    - view_more: link for 'VIEW 더보기' 

<br>


# Pages

## VIEW

## Overview
- 키워드 불국사, 파리에 대해 구현
- 태그 전체, 카페글, 날씨에 대해 구현
- VIEW 페이지는 3개의 옵션, Basic, Timeline, Multimedia가 있다.

### Header
<img width="661" alt="스크린샷 2021-12-08 오후 3 23 40" src="https://user-images.githubusercontent.com/41234227/145158954-b35ad3a6-510e-4c21-b2d6-6138e0859226.png">

### View option choose button
**Basic| Timeline | Multimedia** <br>
<img width="170" alt="스크린샷 2021-12-08 오전 12 00 05" src="https://user-images.githubusercontent.com/41234227/145052977-6c42ad19-de84-41ea-b4d3-5494904256c7.png">

- 이 아이콘 3개 클릭을 통해 뷰 방식을 전환할 수 있다.
### Tag buttons
<img width="659" alt="스크린샷 2021-12-08 오후 4 09 22" src="https://user-images.githubusercontent.com/41234227/145164302-9f142542-ef24-4253-b27b-c994db2945bc.png">

- 각 태그를 눌러서 해당 포스트들을 로딩할 수 있다.
- 현재 전체, 카페글, 날씨 태그에 대해 구현되어 있다.

### Morecontents Link

<img width="801" alt="스크린샷 2021-12-07 오후 9 10 09" src="https://user-images.githubusercontent.com/41234227/145026688-fb04ec95-db89-4a6e-8176-da2db9e5ee79.png">

- 더보기 버튼을 통해 링크로 이동하면 더 많은 VIEW항목을 볼 수 있다.
- 사용된 컴포넌트: MoreContent

### Posts
- 포스트들은 각 3개의 뷰 방식으로 구성될 수 있다.

### 1. View Basic
<img width="767" alt="스크린샷 2021-12-08 오전 12 02 02" src="https://user-images.githubusercontent.com/41234227/145053370-d121a053-d91f-46d7-b883-5e8aa4054ee3.png">

- 기본 뷰 방식

<img width="766" alt="스크린샷 2021-12-08 오전 12 04 37" src="https://user-images.githubusercontent.com/41234227/145053813-45c96286-6dd9-4e32-b54f-16501a1da720.png">

- 카페 글이어서 카페 댓글이 있는 경우는 위 사진과 같이 댓글을 보여주는 컴포넌트인 Comments가 포함되어 있다.
- 각 이미지는 하나만 보여줄 수도 있고, ImageScroll을 이용해 스크롤할 수 있는 이미지들을 보여줄 수 있다. 이는 Mockdata에 이미지 개수가 1개 또는 여러 개냐에 따라 다른 옵션으로 구현되어 있다.
- 해당 글의 작성자의 더 많은 글을 리스트로 보여주는 LinkArea, 또는 회색 박스로 보여주는 GrayboxLink가 있을 수 있다.
- 해당 글과 관련된 태그를 보여주는 컴포넌트인 TagArea가 있을 수 있다.
- 각 글에서 MoreVert(...) 버튼을 통해 공유하기, keep하기를 할 수 있다.

- 사용된 컴포넌트: PostCard(ImageScroll, GrayboxLink, Comments, TagArea, LinkArea, MoreVert)

### 2. View Timeline
<img width="767" alt="스크린샷 2021-12-08 오전 12 05 15" src="https://user-images.githubusercontent.com/41234227/145053918-fdbfc23e-2029-49e2-86a1-06cce2ebb1ff.png">

- 타임라인 뷰 방식. 글을 시간순으로 정렬하여 최신 것부터 보여준다. 같은 날짜끼리는 묶어서 보여준다.
- 이미지를 안보여 줄 수도 있고, ImageScroll을 이용해 스크롤할 수 있는 이미지들을 보여줄 수 있다. 이는 Mockdata에 이미지 개수가 1개 또는 여러 개냐에 따라 다른 옵션으로 구현되어 있다.
- 해당 글의 작성자의 더 많은 글을 리스트로 보여주는 LinkArea가 있을 수 있다.
- 각 글에서 MoreVert(...) 버튼을 통해 공유하기, keep하기를 할 수 있다.

- 사용된 컴포넌트: ViewCardTimeline(ImageScroll,LinkArea, MoreVert)

### 3. View Multimedia
<img width="764" alt="스크린샷 2021-12-08 오전 12 06 32" src="https://user-images.githubusercontent.com/41234227/145054151-2a5eb870-01b6-4adc-bd0f-497476de0522.png">

- 멀티미디어 뷰 방식. 사진을 크게 보여주고 아래 내용과 태그를 보여준다.
- 해당 글과 관련된 태그를 보여주는 컴포넌트인 TagArea가 있을 수 있다.
- 각 글에서 MoreVert(...) 버튼을 통해 공유하기, keep하기를 할 수 있다.

- 사용된 컴포넌트: ViewCardMultimedia(TagArea, MoreVert)

## Components

### Image Scroller (View Basic, View Timeline)
<img width="661" alt="스크린샷 2021-12-08 오후 3 55 49" src="https://user-images.githubusercontent.com/41234227/145162686-e40de01b-0a56-4bef-a1a7-981b642c3531.png">

### Comments for cafe posts (View Basic)
<img width="665" alt="스크린샷 2021-12-08 오후 4 21 41" src="https://user-images.githubusercontent.com/41234227/145165745-7ee18037-b1d2-4de0-bb65-818c9f79187c.png">

### Link for other content (View Basic)
<img width="768" alt="스크린샷 2021-12-07 오후 9 15 19" src="https://user-images.githubusercontent.com/41234227/145027326-3f082500-faef-45ef-9825-c245add7d3d3.png">

### Links for other contents (View Basic, View Timeline)
<img width="650" alt="스크린샷 2021-12-08 오후 4 09 44" src="https://user-images.githubusercontent.com/41234227/145164344-c04f6b93-2a23-4ab0-b18a-cea6320bf6be.png">

### Tags related
<img width="659" alt="스크린샷 2021-12-08 오후 4 10 07" src="https://user-images.githubusercontent.com/41234227/145164395-b5ab90f9-caa6-48da-97f5-dc81ced22717.png">

# Reusable Components

### MoreContent
<img width="801" alt="스크린샷 2021-12-07 오후 9 10 09" src="https://user-images.githubusercontent.com/41234227/145026688-fb04ec95-db89-4a6e-8176-da2db9e5ee79.png">

- 대부분의 화면(인플루언서, VIEW, 위키, 뉴스, 이미지)에서 더보기로 이동하는 항목이 있는데, 이를 컴포넌트화 하여 재사용성을 높였다.
- props를 통해 더보기 앞에 넣을 텍스트와 이동할 링크를 받아온다.

### ImageScroll
- View Basic (In PostCard component)
<img width="661" alt="스크린샷 2021-12-08 오후 3 55 49" src="https://user-images.githubusercontent.com/41234227/145162686-e40de01b-0a56-4bef-a1a7-981b642c3531.png">

- View Timeline (In ViewCardTimeline component)
<img width="659" alt="스크린샷 2021-12-08 오후 3 56 12" src="https://user-images.githubusercontent.com/41234227/145162728-7095e87e-b878-4d45-8d48-329cf9f9c378.png">

- View Influencer (In Influencer component)
<img width="662" alt="스크린샷 2021-12-08 오후 3 56 38" src="https://user-images.githubusercontent.com/41234227/145162770-a510d391-1979-45a0-a208-c9bdb78bf68c.png">

- 위와 같이 3개의 화면에서 각각 다르게 쓰일 수 있다. 
- 모두 css가 달라서 코드 중복을 줄이기 위해 classnames라는 모듈을 활용해서 구현하였다. 

### GrayboxLink 
- View Basic (In PostCard component)
<img width="768" alt="스크린샷 2021-12-07 오후 9 15 19" src="https://user-images.githubusercontent.com/41234227/145027326-3f082500-faef-45ef-9825-c245add7d3d3.png">

- Influencer 
<img width="771" alt="스크린샷 2021-12-07 오후 9 13 41" src="https://user-images.githubusercontent.com/41234227/145027127-a79b0b19-218b-4bc9-ad7a-3da9b94cafd9.png">

- 위와 같이 2개의 화면에서 각각 다르게 쓰일 수 있다. 
- VIEW basic을 위해서는 태그에 들어갈 텍스트를 props로 받고, Influencer를 위해서는 몇개의 더보기가 있는지 숫자를 props로 받는다. 

### LinkArea

<img width="650" alt="스크린샷 2021-12-08 오후 4 09 44" src="https://user-images.githubusercontent.com/41234227/145164344-c04f6b93-2a23-4ab0-b18a-cea6320bf6be.png">

- 위와 같이 해당 포스트의 작성자가 작성한 다른 글들을 추가로 보여준다.
- VIEW basic(PostCard)와 VIEW timeline(ViewCardTimeline)에서 활용된다.

### TagArea

<img width="659" alt="스크린샷 2021-12-08 오후 4 10 07" src="https://user-images.githubusercontent.com/41234227/145164395-b5ab90f9-caa6-48da-97f5-dc81ced22717.png">

- 위와 같이 해당 포스트와 연계된 태그들을 보여주고, 이를 누르면 관련 링크로 이동한다.
- VIEW basic(PostCard)와 VIEW timeline(ViewCardTimeline)에서 활용된다.