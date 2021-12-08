# Event 처리 기능:

Influencer 화면 내에서는 해당 페이지로 이동하는 href, link 기능을 제외하고 두가지가 있습니다.

## 팬하기
- 팬하기 기능은 클릭시 팬이 되었습니다라는 아이콘으로 변경 됩니다 다시 클릭시 팬취소 버튼으로 두가지 상태를 가지고 있습니다.

## 상세보기
- 상세보기 창 같은 경우 버튼을 누르면 해당페이지 상세보기 창을 띄워줍니다, 다시 클릭시 원래 화면으로 돌아가고 두가지의 상태를 활용합니다.

# 상태관리
- 해당 버튼 클릭시 true/false로 상태값을 바꿔주면서 true일시 특정화면을 랜더링하고, false일시 다른 화면을 랜더링하는 두가지 케이스를 다룹니다. 
- 인플루언서의 경우 상태에 따른 화면 변화가 두가지여서 편의상 if case 문이 아닌 T/F로 나누어 손쉽게 분리하였습다 (!prevState)

# Library usage:

## Component 재사용 여부

- 재사용될 여지가 있는 컴포넌트는 재사용을 적극 활용하고 불가능할시 고유 컴포넌트의 형태로 활용 
- Influencer 라이브러리의 경우 map, for each문을 사용하여 주어진 각 데이터값마다 하나의 카드(컨테이너) 안에 필요한 정보들을 내재한 컴포넌트를 만든후 반복문을 돌리는 형태로 구성되어 있습니다.
- Influencer 컴포넌트의 경우 타 화면과의 구조가 크게 달라 컴포넌트가 재활용되지 않고 고유 컴포넌트로 사용되고 있습니다. 
- 하단에 위치한 '더보기란' 기능은 타 화면에서 다양하게 재사용되기에 별도의 컴포넌트로 분리되어 있는 코드를 가져와서 사용하였습니다. (Morecontents component 참고)
- Influencer 컴포넌트에서 조건부로 랜더링되면 image scroller의 기능 역시 view화면에서 동일하게 활용되기 때문에 별도로 컴포넌트화해 활용하였습니다.

# Component description:

## Overview

- 인플루엔서 페이지의 경우, 이미지 스크롤 기능을 활용하여, 키워드에 따라 다른 화면이 랜더링 됩니다. 파리의 경우 이미지 스크롤러 사용하지 않은 화면이 나오고, 불국사의 경우 사진의 개수가 충분하여 이미지 스크롤 화면이 추가됩니다.
- Influencer의 경우 map, for each문을 사용하여 주어진 각 데이터값마다 하나의 카드(컨테이너) 안에 필요한 정보들을 내재한 컴포넌트를 만든후 반복문을 돌리는 형태로 구성되어 있습니다.

### Header
![KakaoTalk_Snapshot_20211208_131225](https://user-images.githubusercontent.com/72987121/145147413-102a66a8-6589-484b-b5d9-da1adde44615.png)

### Overall image of the component
![KakaoTalk_Snapshot_20211208_131256](https://user-images.githubusercontent.com/72987121/145147552-6b0265f8-5f6d-4f70-8389-cda9e21feb40.png)

### Keyword Paris (w no image scroll ver.)
![KakaoTalk_Snapshot_20211208_131438](https://user-images.githubusercontent.com/72987121/145147794-bf2720f8-a54c-401a-8bd1-0e1a45c26f5b.png)

### MoreContent

## Component
- 해당 컴포넌트의 Event 기능으로는 팬하기 기능, scroll details 기능이 있습니다. 
###  Image scroller
![KakaoTalk_Snapshot_20211208_131312](https://user-images.githubusercontent.com/72987121/145147625-52b26097-2b2c-4f47-a08c-ae7f7c23d275.png)

### Fan icon (before onclick event)
![KakaoTalk_Snapshot_20211208_131329](https://user-images.githubusercontent.com/72987121/145147649-adecaf43-bdda-4085-88ca-4c7b676792ef.png)

### Fan icon (after onclick event )
![KakaoTalk_20211208_131345017](https://user-images.githubusercontent.com/72987121/145147691-046b4c5a-df61-4180-aad4-e90e0cf23495.png)

### Overall component after scroll details 
![KakaoTalk_Snapshot_20211208_131405](https://user-images.githubusercontent.com/72987121/145147722-5d2ff118-9982-47ae-ad72-4aa369303372.png)

- 하단에 위치한 '더보기란' 기능은 타 화면에서 다양하게 재사용되기에 별도의 컴포넌트로 분리되어 있는 코드를 가져와서 사용하였습니다. (Morecontents component 참고)
- Influencer 컴포넌트에서 조건부로 랜더링되면 image scroller의 기능 역시 view화면에서 동일하게 활용되기 때문에 별도로 컴포넌트화해 활용하였습니다.

# Mock data:

```
"influencer": { 
            "data": [
            {
              "name": "쏠트몬",
              "type": "여행 전문작가",
              "place": "국내 전문",
              "fans": "팬 9,163",
              "blogdetails": "2012 파워블로그",
              "avatar_name_url": "https://in.naver.com/soltmon?query=%EB%B6%88%EA%B5%AD%EC%82%AC",
              "detailsdepth": ["도심 여행", "선호 여행 리뷰"],
              "title": "경주 가볼만한곳 불타는 단풍 가을 불국사",    
              "content": "가을 경주 가볼만한곳 단풍이 아름다운 불국사입니다. 인기 여행지기도 하고 어릴 때 한 번쯤은 수학여행 등으로 어쩔 수 없이 오게 되는 한국인의 명소 한국에서 학",
              "title_content_url":"https://in.naver.com/soltmon/contents/367697143409280?query=%EB%B6%88%EA%B5%AD%EC%82%AC",
              "date": "2021.11.05",
              "contentsImgURL": ["/images/Bulguksa/influencer/3/1.PNG","/images/Bulguksa/influencer/3/2.PNG","/images/Bulguksa/influencer/3/3.PNG","/images/Bulguksa/influencer/3/4.PNG","/images/Bulguksa/influencer/3/5.PNG","/images/Bulguksa/influencer/3/6.PNG","/images/Bulguksa/influencer/3/7.PNG","/images/Bulguksa/influencer/3/8.PNG","/images/Bulguksa/influencer/3/9.PNG","/images/Bulguksa/influencer/3/10.PNG","/images/Bulguksa/influencer/3/11.PNG"],  
              "key" : "1"
            } ... ],
            "morecontent": "https://m.search.naver.com/search.naver?query=%EA%B2%BD%EC%A3%BC+%EB%B6%88%EA%B5%AD%EC%82%AC&sm=mtb_nmr&where=m_influencer",
            "keyword": "bulguksa"
        }
```

Influencer의 경우, mock data로 

```
- data: array (list of data per component)
    - name: string( 인플루언서 이름 )
    - type: string( 인플루엔서 종류 )
    - place: string( 전문 여행 장소)
    - fans: string( 팬수 )
    - blogdetails: string( 블로그 항목 )
    - avatar_name_url: string( 블로그 이미지 주소 )
    - detailsdepth: array (consist of strings) [블로그 상세 항목]
    - title: string(  글 제목 )
    - content: string( 글 내용 )
    - title_content_url: string( 링크 주소 )
    - date: string( 게시일자 )
    - contentsImgURL: string( 이미지 저장 위치 )
    - key: string( 고유 키값 )
- morecontent: string( 추가 정보 링크 )
- keyword: string( 현재 해당 키워드 )

```