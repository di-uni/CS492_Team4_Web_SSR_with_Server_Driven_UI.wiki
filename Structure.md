# Structure
## Render server
- 사용자의 요청에 따른 페이지를 생성하는 서버(render_server)
    - Nextjs 기반의 서버
    - 3000 port 사용
    - 웹 서버 요청 처리 과정
        1. getServerSideProps를 통해 post 요청을 받는다.
        2. data와 view를 가져와서 각 view의 순서대로 page들을 생성한다.
        3. 해당 page를 web 서버로 보낸다.
## Web server
- 사용자의 요청을 받고 사용자에게 화면을 보여주는 서버(web_server)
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
## DB server
- JSON 기반의 mock data를 저장하고 있는 서버(db_server)
    - json-server를 사용해서 구현
    - 5000 port를 사용
    - web 서버에서 get request가 오면 해당 id에 대한 mock data를 전송한다.