
## Mockdata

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