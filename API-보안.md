### 1. 사용자 정보 저장
#### 구현 사항
사용자로부터  타이어 정보를 받아 데이터를 검증 및 분류 및 데이터 베이스에 저장

#### 이슈 사항
- 어떻게 사용자를 구분하는가?

  - JWT 활용해 사용자를 구분하고 API 보안 역할을 하도록 구현한다.

![](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuKhEoKpDAr7GjLCeJYqgIorIi59ulN3Eg-qxtipTmGKH0aiMvcIMf08btpIjUJDhvPjv4nJUpfoAK8DYW6DoScfniK98VdPgdiBh3NFUJkj4KWQn4LtPcxaJNtTlvN98pKi1EWi0)


***

- 토큰 검증 과정

    ![](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuKhEoKpDAr7GjLCeJYqgIorIi59utRlXpTmjRrisABoPDUNDfhLS41aKDOx9oQd5nGeX-TcfUGglDZMyMJONIPb2SM5EPaaggbaBDxoTrSC5aK4nwytSYQ-xjo9fXxW98UEGcfS2T2i0)

***
- Session   Cookie 방식 대신 JWT을 선택한 이유
    - Session / Cookie 방식
       - 세션은 클라이언트 별로 사용자 정보를 서버에 저장
       - http의 stateless 한 성격을 stateful 하게함

- JWT(Json Web Token)
    - 토큰 기반 인증 방식으로, 필요한 정보를 토큰 body에 저장해 클라이언트가 가지고 있고 그것을 증명서처럼 사용
    - stateless 함

       #### 결론 : 우리 서비스는 로그인 과정을 passport 모듈을 사용하고 있다. 그래서 세션관리가 쉬움. 하지만 REST Architecture의 원칙 Stateless를 지켜야 한다고 생각했고, JWT를 사용하기로 정함.

***

#### 개발 사항

- AccessToken 발급

누구든지 토큰의 내용을 볼 수 있기 때문에 유출되어도 상관없고, 사용자를 구분할 수 있는 최소한의 정보만을 payload에 담았습니다.
```ts
 public accessSign(user): Promise<any> {
        const payload = {
            id: user.id,
        };
        return jwt.sign(payload, this.secret, {
            expiresIn: "5m",
        });
    }
```
- AccessToken 검증

```ts
    public accessVerify(access_token: string) {
        let decoded = null;
        try {
            decoded = jwt.verify(access_token, this.secret);
            return {
                ok: true,
                id: decoded.id,
            };
        } catch (error) {
            return {
                ok: false,
                message: error.message,
            };
        }
    }
```

