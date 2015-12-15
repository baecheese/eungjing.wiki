### 1. 유저 API 관련 정보

                                     ** (세부사항 2 참고)
| * |  uri  | http method | request format** | response format | requires authentication |          
|:---| ---- | ----------- | -------------- | ---------------| -----------: |
| 1 | /user  |  POST   | JOSN  | string - **success** / **fail** | NO | 
| 2 | /user/join  | GET | - | user_form.html | NO   |
| 3 | /user/login | POST | 


### 2. requset format 관련 세부 사항

* 1 (/user, JOSN)

> {
>    "name" : "jing"
>    , "password" : "1234qwer"
>    , "hint_Q" : "1"
>    , "hint_A" : "1"
>    , "job" : "1"
>    , "smoking" : "1"
> }


* 2 (/user/join, user_form.html)



* 3 