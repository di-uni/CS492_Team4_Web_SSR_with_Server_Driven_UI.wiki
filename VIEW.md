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

<참고사항> 3개의 태그에 대해서만 구현 <br>

Keywords: 불국사, 파리 <br>
Tags: 전체, 카페글, 날씨 <br>


There are 3 view options of VIEW page - Basic, Timeline, Multimedia. Each can be chosen by clicking top right most 3 icons like below.

<img width="118" alt="스크린샷 2021-12-08 오전 12 00 05" src="https://user-images.githubusercontent.com/41234227/145052977-6c42ad19-de84-41ea-b4d3-5494904256c7.png">

### View Basic
<img width="767" alt="스크린샷 2021-12-08 오전 12 02 02" src="https://user-images.githubusercontent.com/41234227/145053370-d121a053-d91f-46d7-b883-5e8aa4054ee3.png">
<img width="766" alt="스크린샷 2021-12-08 오전 12 04 37" src="https://user-images.githubusercontent.com/41234227/145053813-45c96286-6dd9-4e32-b54f-16501a1da720.png">

### View Timeline
<img width="767" alt="스크린샷 2021-12-08 오전 12 05 15" src="https://user-images.githubusercontent.com/41234227/145053918-fdbfc23e-2029-49e2-86a1-06cce2ebb1ff.png">

### View Multimedia
<img width="764" alt="스크린샷 2021-12-08 오전 12 06 32" src="https://user-images.githubusercontent.com/41234227/145054151-2a5eb870-01b6-4adc-bd0f-497476de0522.png">


# Reusable Components

### MoreContent
<img width="801" alt="스크린샷 2021-12-07 오후 9 10 09" src="https://user-images.githubusercontent.com/41234227/145026688-fb04ec95-db89-4a6e-8176-da2db9e5ee79.png">

### ImageScroll
<img width="767" alt="스크린샷 2021-12-07 오후 9 12 34" src="https://user-images.githubusercontent.com/41234227/145026987-90b218c4-e2f1-4fc6-bd90-e1435f64bfff.png">

<img width="767" alt="스크린샷 2021-12-07 오후 9 14 29" src="https://user-images.githubusercontent.com/41234227/145027222-95eaa982-d788-4ea4-a2c8-e8ab4d095136.png">

### GrayboxLink
<img width="768" alt="스크린샷 2021-12-07 오후 9 15 19" src="https://user-images.githubusercontent.com/41234227/145027326-3f082500-faef-45ef-9825-c245add7d3d3.png">
<img width="771" alt="스크린샷 2021-12-07 오후 9 13 41" src="https://user-images.githubusercontent.com/41234227/145027127-a79b0b19-218b-4bc9-ad7a-3da9b94cafd9.png">
