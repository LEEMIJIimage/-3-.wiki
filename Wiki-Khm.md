## 20220117 공부 내용
*React/Express

0. package.json 설정
    ```
    npm init
    ```

1. 설치

    1-1. Express 설치
    ```
    npm install express
    ```

    1-2. express-react-views 설치
    ```
    npm install express-react-views
    ```

    1-3. react, react-dom 설치
    ```
    npm install react react-dom
    ```

2. server 설정

    2-1. server폴더 생성

    2-2. server.js 생성 후 설정
    ```
    import express from "express";
    import react_view from "express-react-views";
    import homeRouter from "./Router/homeRouter.js";
    
    const app = express(); //서버 구축
    const PORT = 4000;
    
    app.set("views", __dirname + "/views");
    app.set("view engine", "jsx");
    app.engine("jsx", react_view.createEngine());
    
    app.use("/", homeRouter); //라우터 생성(use 사용 : middleware 역할)

    app.listen(PORT , ()=>console.log(`Hi! This is ${PORT} port!`);
    ```

   -> 오류 발생!
    ```
    app.set("views", __dirname + "/views");
                 ^
    ReferenceError: __dirname is not defined in ES module scope
    ```
   -> 해결 방법(추가 하기)
    ```
    import path from "path";
    import { fileURLToPath } from "url";

    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);
    ```
   2-3. 오류 수정 후 server.js
    ```    
    import express from "express";
    import react_view from "express-react-views";
    import homeRouter from "./Router/homeRouter.js";

    import path from "path";
    import { fileURLToPath } from "url";

    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);

    const PORT = 5000;

    const app = express();

    app.set("views", __dirname + "/views");
    app.set("view engine", "jsx");
    app.engine("jsx", react_view.createEngine());
   
    app.use("/", homeRouter);

    app.listen(PORT, () => console.log(`Hi! This is ${PORT} port!`));
    ```
3. views 폴더 생성

    3-1. index.jsx(react) 파일 생성(views 폴더 안)

4. Router 폴더 생성

    4-1. / ,/login router 생성
    ```
    import express from "express";
    import { home, login } from "../Controller/homeController.js";
    const homeRouter = express.Router();

    homeRouter.get("/", home);
    homeRouter.get("/login", login);

    export default homeRouter;

    ```
5. Controller 폴더 생성

    5-1. home, login 컨트롤러 생성 생성
    ```
    export const home = (req, res) => {
      res.render("index", { name: "John" }); //views 파일 안의 index.jsx 렌더링
    };
    export const login = (req, res) => {
      res.render("login", { name: "John" });
    };
    ```


*파일 구조

server 
> └ Controller
>> └ homeController.js

> └ Router
>>└ homeRouter.js

> └ views
>>└ index.jsx

>>└ login.jsx

> └ server.js        



## 20220203 db 구축

0. mongodb 설치

  https://www.mongodb.com/try/download/community
     
  0-1.설치 확인
     mongodb가 설치된 파일에서 cmd를 열어 mongo 입력!
     
   