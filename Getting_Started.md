## How to run project
### Install
```
$ git clone https://github.com/di-uni/CS492_Team4_Web_SSR_with_Server_Driven_UI.git
$ cd CS492_Team4_Web_SSR_with_Server_Driven_UI
```
Clone the project and install all packages required for this project   

### Run web server
```
$ cd web_server
$ npm install 
$ npm run web
```
### Run db server
```
$ cd ..
$ cd db_server
$ npm install 
$ npm run json
```

### Run render server (Dev)
```
$ cd ..
$ cd render_server
$ npm install 
$ npm run dev
```
Runs the project in the development mode.   

### Run render server (Build)
```
(in render_server directory)
$ npm run build
$ npm run start
```
Runs the project after build.

### Run web server
```
$ cd web_server
$ npm run web
```
Open https://localhost:4000 to view it in the browser.

### View option
```
?id : Default : Bulguksa, Possible(only one id) : ex) id=Bulgulsa, id=Paris, id=WorkLaterDrinkNow, Impossible : Other keywords
?view : Default : all, Possible(multiple views) : ex) views[]=review, views[]=influencer&views[]=photo, Impossible : Nothing(But not loaded)
```