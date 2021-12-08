# Mock data

```
{
            "wiki_posts": [
                {
                    "publisherURL": "http://www.bulguksa.or.kr/",
                    "publisherImgURL": "/images/Bulguksa/wiki/1.png",
                    "publisher": "www.bulguksa.or.kr",
                    "date": "",
                    "postURL": "http://www.bulguksa.or.kr/",
                    "title": "세계문화유산 불국사",
                    "contents": "1… 행사 사진 BULGUK GALLERY 제49회 신라문화 영산대재와 천… 오시는 길 개인정보처리방침 서비스이용약관 경상북도 경주시 불국로 385 (진현동 15-1) l Tel. 054)746-9913 ㅣ FAX 054)746-1476 ㅣ Email ************@*******.*** 불국사 템플스테이 Tel. 054)746-0983 bulguksa...",
                    "contentsImgURL": "",
                    "relation": "",
                    "content_links": [
                        {
                            "link_name": "관람안내",
                            "link_url": "http://www.bulguksa.or.kr/bbs/content.php?co_id=application"
                        }, ...
                    ]
                }, ...
            ],
            "wiki_more": "https://m.search.naver.com/search.naver?page=2&query=%EA%B2%BD%EC%A3%BC+%EB%B6%88%EA%B5%AD%EC%82%AC&sm=mtb_pge&start=1&where=m_web"
        }
```
```
- mock data for wiki
    - wiki_posts : array of json(for wiki post card component)
        - publisherURL : string(for post card header link)
        - publisherImgURL: string(for post card header thumbnail image)
        - publisher: string(for post card header thumbnail text)
        - date: string(not used)
        - postURL: string(for post card body link)
        - title: string(for post card header title text)
        - contents: string(for post card body text)
        - contentsImgURL: string(not used)
        - relation: string(not used)
        - content_links: array of json(for post card body link list)
            - link_name: string(for post card body link list title)
            - link_url: string(for post card body link list link)
    - wiki_more : string(for more content)
```