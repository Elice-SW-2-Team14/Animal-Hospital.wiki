# POST 병원등록상태 추가
```ruby
https://{도메인}/hostpitalRegStatus/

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

![image](https://user-images.githubusercontent.com/93240443/178300125-4a73d23d-9be5-48c0-b37b-c0b82f0ecf18.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 존재하는 이름으로 추가</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178300161-3fc3dd58-bdf6-46b5-9989-0828aa3212ff.png)

</div>
</details>
<br>

# GET 병원등록상태 목록
```ruby
https://{도메인}/hostpitalRegStatus/list

```

파라미터 |  
-- | --
없음 | 없음

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178300322-dbdeed24-8cc2-4931-bc90-55384d4d9cc0.png)

</div>
</details>
<br>

# GET 병원등록상태 상세내역
```ruby
https://{도메인}/hostpitalRegStatus/:hospRegStatusId

```

파라미터 |  
-- | --
hospRegStatusId | 병원등록상태 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178300591-ea25953e-f393-4bc2-8c32-670c3e4ec4a9.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178301414-3f0168a0-d223-428f-aed5-c7f0d16ffb5d.png)

</div>
</details>
<br>

# PATCH 병원상태 수정
```ruby
https://{도메인}/hostpitalRegStatus/:hospRegStatusId

```

파라미터 |  
-- | --
hospRegStatusId | 병원등록상태 _id 값

```Json
{
    "name": "test1"
}
```

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178301061-4efdc007-91b7-430f-89ef-82b0a4b268f0.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178301522-26ad6f70-ab9c-49b5-be65-963542a4c5e0.png)

</div>
</details>
<br>

# DELETE 병원상태 삭제
```ruby
https://{도메인}/hostpitalRegStatus/:hospRegStatusId

```

파라미터 |  
-- | --
hospRegStatusId| 병원등록상태 _id 값

<details>
<summary> <b> 정상동작 </b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178301184-0c6e7fbe-27ba-4693-9a91-a4c2222406ce.png)

</div>
</details>
<br>

<details>
<summary> <b> 오류 - 잘못된 Id로 조회</b>  </summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/93240443/178301744-04e6fde4-d665-447d-8086-1f104bc49466.png)

</div>
</details>
<br>

***
<br>
<br>
