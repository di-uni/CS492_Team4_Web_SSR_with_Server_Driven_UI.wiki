# Overview
<img width="660" alt="스크린샷 2021-12-08 오후 4 52 20" src="https://user-images.githubusercontent.com/41234227/145169693-5db40d7d-48a9-4822-b08b-c9a77c62792a.png">

- 키워드 파리에 대해 구현
- 태그 클릭시 링크 이동
- 9개의 이미지
- 더보기 클릭시 링크 이동

# Page Details
## Header
<img width="661" alt="스크린샷 2021-12-08 오후 4 47 24" src="https://user-images.githubusercontent.com/41234227/145169087-424acf64-1803-49aa-8952-85d0732def30.png">

<br>

## Tag buttons
<img width="659" alt="스크린샷 2021-12-08 오후 4 47 45" src="https://user-images.githubusercontent.com/41234227/145169111-fb12d284-6fec-479f-8427-317b6926d458.png">

- 클릭시 관련 태그의 이미지들을 보여주는 링크로 이동
<br>

## Image Lists
<img width="661" alt="스크린샷 2021-12-08 오후 4 47 57" src="https://user-images.githubusercontent.com/41234227/145169149-c0483674-32f6-4ebb-955a-d670ea637e91.png">

- 클릭시 관련 이미지의 포스트 링크로 이동
- Resposive하게 작동하여 브라우저 크기를 줄일 시 정사각형모양을 유지하며 작아짐
- 사용된 컴포넌트: StandardImageList

<br>

## Morecontents Link
<img width="660" alt="스크린샷 2021-12-08 오후 4 48 47" src="https://user-images.githubusercontent.com/41234227/145169254-5132eb03-96c5-4291-8db9-3b976009a8d3.png">

- 사용된 컴포넌트: MoreContent
<br>
<br>

# Mockdata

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
```

<br>