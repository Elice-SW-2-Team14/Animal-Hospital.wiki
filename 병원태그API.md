# POST 병원태그 추가
```ruby
https://{도메인}/hostpitalTag/

```

파라미터 |  
-- | --
없음 | 없음


```Json
{
    "name": "test"
    "image": "1"
}
```

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178314808-0c179ff1-f91e-4f67-b8a5-9c76a1b147ae.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 존재하는 이름으로 추가 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178314870-d2f28118-ee14-4fd9-852c-5323ac85d97b.png)

</div>
</details>

<details>
<summary> <b> 오류 - 이름을 입력하지 않을 때 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316986-75319ca7-d502-4631-a21f-ae94684cffff.png)

</div>
</details>
<br>

# GET 병원태그 목록
```ruby
https://{도메인}/hostpitalTag/list

```

파라미터 |  
-- | --
없음 | 없음

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178315003-081bda10-c601-4322-8479-1a399d4fdccb.png)

</div>
</details>
<br>

# GET 병원태그 상세내역
```ruby
https://{도메인}/hostpitalTag/:hospTagId

```

파라미터 |  
-- | --
hospTagId| 병원태그 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178315680-b668653e-299e-42a7-9dd0-14e6f38c22c4.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316688-c32ea558-e5b8-4658-a236-be7ea9903a21.png)

</div>
</details>
<br>

# PATCH 병원태그 수정
```ruby
https://{도메인}/hostpitalTag/:hospTagId

```

파라미터 |  
-- | --
hospTagId| 병원태그 _id 값

```Json
{
    "name": "test1"
    "image: : "ads"
}
```

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316090-3b81ba02-cb51-4f12-abc7-aeae14b2df78.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316767-250643fc-aa4a-4979-be59-742924cda73a.png)

</div>
</details>
<br>

# DELETE 병원태그 삭제
```ruby
https://{도메인}/hostpitalTag/:hospTagId

```

파라미터 |  
-- | --
hospTagId| 병원태그 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316230-35f9e1c0-2b88-41de-9a9f-5d76bceb69cc.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178316838-91360f1e-f62c-4044-a562-90cbfef44c82.png)

</div>
</details>
<br>

***
<br>
<br>
