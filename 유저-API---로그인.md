### 1. 유저 API 관련 정보

| * |  uri  | http method | request format** | response format | requires authentication |          
|:---| ---- | ----------- | -------------- | ---------------| ----------- |
| 1 | /user  |  POST   | JOSN  | string - **success** / **fail** | NO | 
| 2 | /user/join  | GET | - | user_form.html | NO   |
| 3 | /user/<string:user_name> | GET | userDao.py → find_user | jsonify(user.__dict__) ->? | YES | 
| 4 | /user/login | POST | - | **True** → form_eungalog / **False** | NO ||


### 2. requset format 관련 세부 사항

* 1
 - /user [JOSN]


           {
              "name" : "jing"
              , "password" : "1234qwer"
              , "hint_Q" : "1"
              , "hint_A" : "1"
              , "job" : "1"
              , "smoking" : "1"
           }


* 2
  -  /user/join
  - [user_form.html](https://github.com/baecheese/eungjing/blob/master/templates/user_form.html)


* 3
  - /user/<string:user_name>
  - [userDao.py](https://github.com/baecheese/eungjing/blob/master/repository/userDao.py)


* 4
  - /user/login
  - [eungalog.html](https://github.com/baecheese/eungjing/blob/master/templates/eungalog.html)