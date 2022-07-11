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
