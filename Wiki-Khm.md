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

    2-1. src폴더 생성

    2-2. server.js 생성 후 설정
```javascript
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
```javascript
    app.set("views", __dirname + "/views");
                 ^
    ReferenceError: __dirname is not defined in ES module scope
```
   -> 해결 방법(추가 하기)
```javascript
    import path from "path";
    import { fileURLToPath } from "url";

    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);
```
   2-3. 오류 수정 후 server.js
```javascript   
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
```javascript
    import express from "express";
    import { home, login } from "../Controller/homeController.js";
    const homeRouter = express.Router();

    homeRouter.get("/", home);
    homeRouter.get("/login", login);

    export default homeRouter;

```
5. Controller 폴더 생성

    5-1. home, login 컨트롤러 생성 생성
```javascript
    export const home = (req, res) => {
      res.render("index", { name: "John" }); //views 파일 안의 index.jsx 렌더링
    };
    export const login = (req, res) => {
      res.render("login", { name: "John" });
    };
```


*파일 구조

src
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
     
   ![mongo](https://user-images.githubusercontent.com/73984822/152285091-60abc0c7-dba4-45a5-a865-ee16844aa43c.png)
    ->위 사진 처럼 뜨면 설치 완료

1. mongoose 설치하기
/monogoose : mongodb와 nodejs의 사이에서 쉽게 통신할수 있도록 도와주는 라이브러리


2. mongodb와 express 연결

    2-1. src 폴더안 db.js 생성

```javascript
    import mongoose from "mongoose";

    mongoose.connect("cmd창에 뜨는 mongodb주소/db이름");  

    const db = mongoose.connection;  //db 연결 확인

    db.on("error", (error) => console.log("DB Error ", error)); 
    db.once("open", () => console.log("DB is opened!")); //db와 연결됐을 시 단 한번 호출!
```



   2-2. db 모델 생성
   1. src 폴더안 models 폴더 생성
   2. models 폴더 안 Sensor.js 파일 생성

   2-3. Schema



```javascript
    import mongoose from "mongoose";

    const sensorSchema = new mongoose.Schema({  //데이터 구조를 만들기 위해 schema 생성
       temp: Number,   //온도 : 숫자(로 받기)
       humidity: Number,  //습도 : 숫자(로 받기)
       liuminance: Number,  //조도 : 숫자(로 받기)
       soil_humidity: Number,  //토양 수분 : 숫자(로 받기)
    });

    const Sensor = mongoose.model("Sensor", sensorSchema);  //위의 schema를  sensor 모델로 설정 //"Sensor" -> modelname / sensorSchema -> 모델로 만들 schema

    export default Sensor;  //다른 파일에서 사용하기 위해 export
```


## CORS 미들웨어 설정

```javascript
const cors = require('core')

const corsOptions = {
    origin : '허용하고자 하는 도메인 ("localhost:3000")',

app.use(cors(corsOptions));
};
```
