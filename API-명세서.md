# RESTful 원칙

- 첫 번째, URI는 정보의 자원을 표현해야 한다.
- 두 번째, 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현한다.

# POST 병원상태 추가
```ruby
https://{도메인}/hostpitalStatus/

```

파라미터 |  
-- | --
없음 | 없음


```Json
{
    "name": "test"
}
```

<details>
<summary> <b> 정상동작</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178256805-b287e753-79b3-47ab-a9d1-d6bad994d4e7.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 존재하는 이름으로 추가</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178257023-234d564f-68f5-43f2-9cbd-bf31bf1f3086.png)

</div>
</details>
<br>

# GET 병원상태 목록
```ruby
https://{도메인}/hostpitalStatus/list

```

파라미터 |  
-- | --
없음 | 없음

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178259456-d3ebee0e-5d6b-4b4e-8c76-9d96b92db4fa.png)

</div>
</details>
<br>

# GET 병원상태 상세내역
```ruby
https://{도메인}/hostpitalStatus/:hospStatusId

```

파라미터 |  
-- | --
hospStatusId | 병원상태 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178281182-911a9fae-e94a-4b0e-b10d-92a31e37dd05.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178281302-6163cf14-9929-4780-821f-72137c2f188a.png)

</div>
</details>
<br>

# PATCH 병원상태 수정
```ruby
https://{도메인}/hostpitalStatus/:hospStatusId

```

파라미터 |  
-- | --
hospStatusId | 병원상태 _id 값

```Json
{
    "name": "test1"
}
```

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178281915-4e0d3cc9-d5a5-4c5f-9515-25772c108866.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178282039-e2dc6de2-d935-4d8f-966f-10181b0f5974.png)

</div>
</details>
<br>

# DELETE 병원상태 삭제
```ruby
https://{도메인}/hostpitalStatus/:hospStatusId

```

파라미터 |  
-- | --
hospStatusId | 병원상태 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178283217-eadbf2c2-fe63-4d80-a24c-bdc0b19d9a9b.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178283090-30aa0ce8-53f7-4402-8c48-d550daff2f49.png)

</div>
</details>
<br>

***
<br>
<br>

# 요청상태

## 성공
상태코드 |  
-- | --
200 | 클라이언트의 요청을 정상적으로 수행함
201 | 클라이언트가 어떠한 리소스 생성을 요청, 해당 리소스가 성공적으로 생성됨(POST를 통한 리소스 생성 작업 시)


## 실패
상태코드 |  
-- | --
400 | 클라이언트의 요청이 부적절 할 경우 사용하는 응답 코드
401 | 클라이언트가 인증되지 않은 상태에서 보호된 리소스를 요청했을 때 사용하는 응답 코드
  | (로그인 하지 않은 유저가 로그인 했을 때, 요청 가능한 리소스를 요청했을 때)
403 | 유저 인증상태와 관계 없이 응답하고 싶지 않은 리소스를 클라이언트가 요청했을 때 사용하는 응답 코드
  | (403 보다는 400이나 404를 사용할 것을 권고. 403 자체가 리소스가 존재한다는 뜻이기 때문에)
405 | 클라이언트가 요청한 리소스에서는 사용 불가능한 Method를 이용했을 경우 사용하는 응답 코드


## 기타
상태코드 |  
-- | --
301 | 클라이언트가 요청한 리소스에 대한 URI가 변경 되었을 때 사용하는 응답 코드
  | (응답 시 Location header에 변경된 URI를 적어 줘야 합니다.)
500 | 서버에 문제가 있을 경우 사용하는 응답 코드










Ref. [NHN CLOUD](https://meetup.toast.com/posts/92)