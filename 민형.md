Welcome to the CS492_Team4_Web_SSR_with_Server_Driven_UI wiki!

Our project is developing render server and web server to implement N pages of Naver mobile search page (https://m.naver.com). Web_SSR_with_Server_Driven_UI is from KAIST CS492 class.

This wiki contains the following pages:

- Introduction - This page
- Getting Started
- Structure
    - Render server: 
        - Nextjs 기반의 서버
        - 3000 port 사용
        - 웹 서버 요청 처리 과정
            1. getServerSideProps를 통해 post 요청을 받는다.
            2. data와 view를 가져와서 각 view의 순서대로 page들을 생성한다.
            3. 해당 page를 web 서버로 보낸다.
    - Web server: 
        - Express, Axios를 사용해서 구현
        - 4000 port를 사용
        - 사용자 요청 처리 과정
            1. 사용자 요청이 오면 id를 검사한다. 비어있다면 불국사로 인식한다.
            2. 유효한 id면 다음 단계로 넘어가고 아니면 404 error를 보낸다.
            3. view를 검사한다. 비어있다면 존재하는 모든 view로 설정한다.
            4. 해당 id에 해당하는 mock data를 db 서버에서 가져온다.
            5. mock data의 view 정보를 기반으로 유효한 view 목록을 설정한다.
            6. web 서버에 mock data, view 목록을 포함한 post request를 보내고 응답을 기다린다.
            7. 웹 서버에서 보낸 html 화면을 사용자에게 전송한다.
    - DB server: JSON 기반의 mock data를 저장하고 있는 서버
        - json-server를 사용해서 구현
        - 5000 port를 사용
        - web 서버에서 get request가 오면 해당 id에 대한 mock data를 전송한다.
- Mock data
    - Bulguksa(only for keyword Bulguksa): 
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
    - Wiki(for all keyword): 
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
- Pages
    - Wiki : 모든 id마다 wiki view가 있다.
        - header와 body로 구성되었다.
        - header에는 thumbnail, title, subtitle로 되어있고 각 부분에 링크가 걸려있다.
        - header 우측 상단의 button은 클릭 시 morevert 항목을 불러오고, 지운다.
        - body에는 link의 list, discription으로 되어있고, link의 list는 각 항목마다 다른 페이지로 링크가 걸려있다.
    - Bulguksa : 불국사의 고유 UI이다. 이 중 세 페이지를 구현했다.
        - header(공통)
            - header는 모든 페이지마다 존재하며, sticky 속성을 가진다.
            - header의 button을 클릭 시 원본은 해당 페이지로 링크가 걸려있으나, page component를 변경하는 방식으로 구현했다.(hook을 사용하기 위해서 변경)
        - 첫 번째 페이지
            - 불국사의 사진들, 기본 정보와 주변 문화재를 보여준다.
            - 불국사의 사진들과 주변 문화재의 경우 보이지 않는 스크롤을 사용했으며 각 항목마다 포토 페이지로 링크가 걸려있다.
            - 불국사의 사진들의 경우 전체 사진의 수를 스크롤 우측 하단에 표시한다.
            - 버튼을 클릭 시 각각 지도, 공유하기와 연동되며, 이 중 공유하기를 구현했다.(Naver API 사용하기 위해서)
        - 두 번째 페이지
            - 비디오, 기본 정보, 설명, 부가정보를 보여준다.
            - 비디오의 경우 재생이 되지 않으며, 재생 시간을 우측 하단에 표시하고, 누르면 해당 페이지로 링크된다.
            - 버튼을 클릭 시 각각 지도, 공유하기와 연동되며, 이 중 고유하기를 구현했다.(Naver API 사용하기 위해서)
            - 설명의 경우 더보기를 누르면 지식백과의 항목으로 링크된다.
            - 부가정보의 경우 각 항목마다 지식백과의 해당 항목으로 링크가 걸려있다.
        - 세 번째 페이지
            - 사진들을 보여준다.
            - 사진을 넣을 때 사진의 높이와 너비의 비율을 유지하고, 각 줄마다 같은 높이가 되며 가로를 꽉 채우도록 크기를 조절한다.
            - 기본으로 12개의 사진들을 보여주고 펼쳐보기를 누를 때마다 12개의 사진들을 추가하며, 접기를 누르면 12개의 사진만 남기고 나머지를 지운다.
- Reusable Components
- Naver 공유하기 api
