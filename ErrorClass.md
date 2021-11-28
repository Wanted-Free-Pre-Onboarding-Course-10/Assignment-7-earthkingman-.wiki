
- Error Class 생성

코드 중복을 최소화하기 위해 에러 클래스를 생성했습니다.
```js
class HttpException extends Error {
  status: number;
  message: string;
  constructor(status: number, message: string) {
    super(message);
    this.status = status;
    this.message = message;
  }
}
 
export default HttpException;
```

- Error 오류 처리 미들웨어
```js
import { NextFunction, Request, Response } from 'express';
import HttpException from '../exceptions/HttpException';
 
function errorMiddleware(error: HttpException, request: Request, response: Response, next: NextFunction) {
  const status = error.status || 500;
  const message = error.message || 'Something went wrong';
  response
    .status(status)
    .send({
      status,
      message,
    })
}
 
export default errorMiddleware;
```

- app.ts
errorMiddleware를 가장 하단에 배치합니다

```js
~~
export class Application {
  private _server: Express;

  constructor() {
    this._server = express();
    this._server.set('host', process.env.HOST || 'localhost');
    this._server.set('port', process.env.PORT || 3000);
    this._server.use(passport.initialize());
    this._server.use(bodyParser.json());
    this._server.use(bodyParser.urlencoded({ extended: true }));
    this._server.use(cookieParser());
    this._server.use(applicationRouter);
    this._server.use(errorMiddleware)
  }

  public startServer(): void {
    const host: string = this._server.get('host');
    const port: number = this._server.get('port');
    this._server.listen(port, host, () => {
      createConnection().then(async (connection) => {

      });
      console.log(`Server started at http://${host}:${port}`);
    });
  }
}
~~
```
- Contoller (예시코드)

next() 함수로 어떠한 내용을 전달하는 경우('route'라는 문자열 제외), Express는 현재의 요청에 오류가 있는 것으로 간주하며, 오류 처리와 관련되지 않은 나머지 라우팅 및 미들웨어 함수를 건너뜁니다.


```js
  public async signup(req: Request, res: Response, next: NextFunction): Promise<any> {
        this.userService = new UserService();
        const { email, password } = req.body;
        const encryptedPassword = await bcrypt.hashSync(password, +process.env.SALT_ROUNDS);
        try {
            const { exUser, newUser } = await this.userService.createUser({ email: email, password: encryptedPassword });
            if (exUser) {
                next(new HttpException(400, "Email duplicated"));
            }
            else {
                const userInfo = {
                    id: newUser.id,
                    email: newUser.email
                }
                res.status(200).json({
                    result: true,
                    userInfo: userInfo,
                    message: "signup successful",
                });
            }
        }
        catch (error) {
            next(new HttpException(400, error.message));
        }
    }
```
