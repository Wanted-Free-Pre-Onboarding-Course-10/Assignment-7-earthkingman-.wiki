## 구현 사항
사용자로부터  타이어 정보를 받아 데이터를 검증 및 분류 및 데이터 베이스에 저장

### 시퀀스 다이어그램
![](http://www.plantuml.com/plantuml/png/hPFFQi904CRl-nHpr4DVm4EnHszz1K4fWahHzBwjjfHegGLJRKX2MggsO65P8oZO5yhClaDtHK9Q0wNII_wmCx_vvlkIOjigjwoBHfsfomZz3VaHFQwKlOAZOw2kXx8B1Q2hERdl50nYmO5k-kI5ol50TVYsFW8A7LoO6wTWaiFfdEnN0r5ZHtMyF2lNBL1EXBqru9tGJQeh32jvGHdg1zr5ey4EWuFn5XtSqem3EJRv76BvIQvWEsLQupu12dkZ30JjuPRpB9JRPnbjtnRs7x2tJ8sXjIPEalEJqnAGEoJvmT8dAKOYWiGRlLoRjN0MQ14frrBwGYzUB5aM9QCwbfocVkwyt6hNccVvNzpOsVddbNz-44a9gzRRrSFZD4aSdEDXwMNRueL6sHC7grLhb2eusG2DH2m5eBZ_TzUgpGehwel-rxu0)
### 1.이슈 사항
 #### 타이어 정보를 어디서 어떻게 받아올 것이고, 어떻게 구현 할 것인가?
1. 먼저 사용자로부터 해당 차종(trimId)데이터를 수집합니다. 그리고 이 해당 trimId가 우리 데이터 베이스에 존재하는지 확인합니다. 존재하는 trimId와 존재하지 않는 trimId로 구분합니다.
<img src="https://images.velog.io/images/earthkingman/post/7426371e-b0e5-45d4-87b9-35ca2ccc44cf/image.png" height="400px" width="800px">

```ts
     public async findTrimById(trimList) {
        const exTrimList = [];
        const noExTrimList = [];
        for (let i = 0; i < trimList.length; i++) {
            const trim = await this.trimRepository.findOne({
                where: { id: trimList[i].trimId }
            })
            if (!trim) {
                const info = {
                    user: trimList[i].id,
                    trimId: trimList[i].trimId
                }
                noExTrimList.push(info);
            } else {
                const info = {
                    user: trimList[i].id,
                    trimId: trimList[i].trimId
                }
                exTrimList.push(info);
            }
        }
        const checkTrimList = {
            noExTrimList: noExTrimList,
            exTrimList: exTrimList
        }
        return checkTrimList;
    }
```

2. 데이터베이스에 존재하지 않는 trimId리스트는 카닥 공공 API 서버로 데이터를 요청합니다. 그리고 필요한 데이터만 추출합니다. 


<img src="https://images.velog.io/images/earthkingman/post/c389da66-7393-4d17-b272-7defeb72893f/image.png" height="400px" width="600px">

카닥 API 서버에 해당 trimId가 없는 경우,
해당 타이어 정보가 제대로 저장되어 있지 않은 경우엔 Parameter가 잘못된 (범위, 값 등)으로 판단하여 400 Bad Request를 응답합니다.

<img src="https://images.velog.io/images/earthkingman/post/dc504421-192f-470d-9bab-651c04e10877/image.png" height="400px" width="600px">


```ts
    public async getDataFromCardoc(trimList): Promise<any> {
        const data = [];
        const parseNoExData = [];
        const exData = trimList.exTrimList;
        for (let i = 0; i < trimList.noExTrimList.length; i++) {
            const apiData = await carcodapi.getCordocApi(trimList.noExTrimList[i].trimId)
            // 공공 API에 해당 TRIMID가 없는 경우
            if (apiData.message == ERROR_MESSAGE.TRIM_NOT_FOUND_EXCEPTION)
                return {
                    trimId: apiData.trimId,
                    message: ERROR_MESSAGE.TRIM_NOT_FOUND_EXCEPTION
                }
            data.push(apiData.data)
            const parsInfo = {
                user: trimList.noExTrimList[i].user,
                trimId: trimList.noExTrimList[i].trimId,
                frontTire: await this.parsingInfo(data[i].frontTire),
                rearTire: await this.parsingInfo(data[i].rearTire)
            }
            // 타이어 비정상 경우
            if (parsInfo.frontTire == ERROR_MESSAGE.TIRE_IFNO_EXCEPTION || parsInfo.rearTire == ERROR_MESSAGE.TIRE_IFNO_EXCEPTION)
                return {
                    trimId: apiData.trimId,
                    message: ERROR_MESSAGE.TIRE_IFNO_EXCEPTION
                };
            parseNoExData.push(parsInfo);
        }
        return {
            message: "SUCCESS",
            data: { parseNoExData, exData },
        };
    }
```

3.DataBase에 존재하는 trimId라면 타이어 정보를 받아올 필요가 없습니다. 해당 유저와 trimId를 연결시켜 데이터베이스에 저장하면됩니다.


```ts
    public async linkTireInfo(data): Promise<any> {
        for (let i = 0; i < data.exData.length; i++) {
            const trimId = data.exData[i].trimId;
            const exUser = await this.userRepository.findOne({
                where: {
                    username: data.exData[i].user
                }, relations: ['trims']
            })
            const trim = await this.trimRepository.findOne({ id: trimId });
            exUser.trims.push(trim);
            await this.userRepository.save(exUser);
        }
    }
```

### 2.이슈 사항
 #### 사용자들 데이터에서 비정상적인 데이터와 정상적인 데이터가 들어오는 경우는 어떻게 해야할까?
만약 5명중 1명만 데이터가 정상적이지 않은 경우에도 나머지 정상적인 사람의 데이터는 처리하려고 생각했었습니다. 하지만 한 번의 요청에 개별적인 응답 Response는 불가능 하다고 생각이 들어
5명의 데이터가 들어올 경우 한명이라도 요청 데이터가 이상하거나 공공 API서버에 존재하지 않는 trimId를 보낸다면 400 Request를 응답했습니다.


### 3. 이슈 사항
#### 만약 여러명의 데이터를 데이터베이스에 저장하다 오류가 생기는 경우는 어떻게 처리해야 할까? 데이터 무결성을 어떻게 지킬 수 있을까?
한 트랜잭션을 사용해서 해결했습니다. 개별적으로 트랜잭션을  실행시키려고 했으나, 누구의 데이터는 저장이 되고, 누구의 데이터는 저장이 안된다면 데이터의 무결성이 깨질 수 있다고 생각이 들었기 때문입니다.
```ts
    public async createTireAndTrim(data): Promise<any> {
        console.log(data);
        const queryRunner: QueryRunner = getConnection().createQueryRunner();
        await queryRunner.connect();
        await queryRunner.startTransaction();
        try {
            for (let i = 0; i < data.parseNoExData.length; i++) {
                const frontTire = data.parseNoExData[i].frontTire;
                const rearTire = data.parseNoExData[i].rearTire;
                const trimId = data.parseNoExData[i].trimId;
                const exUser = await this.userRepository.findOne({
                    where: {
                        username: data.parseNoExData[i].user
                    }, relations: ['trims']
                })
                const trim = await this.trimRepository.save({ id: trimId });
                exUser.trims.push(trim);
                await queryRunner.manager.getRepository(User).save(exUser);
                this.createTireInfo(queryRunner, frontTire, rearTire, trim);
            }
            await queryRunner.commitTransaction();
        } catch (error) {
            console.error(error);
            await queryRunner.rollbackTransaction();
            throw error;
        } finally {
            await queryRunner.release();
        }
    }
```

