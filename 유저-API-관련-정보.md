### 1. 유저 API 관련 정보

| * |  uri  | http method | request format | response format | requires authentication |          
|:---| ---- | ----------- | -------------- | ---------------| ----------- |
| 1 | /user  |  POST   | JOSN  | string - **success** / **fail** | NO |
| 2 | /user/form | GET | - | user_form.html | NO |
| 3 | /user/login | POST | - | True(**form_eungalog**) / **False** | NO |
| 4 | /user/<string:user_name> | GET | - | jsonify(user.__dict__) | YES ||

### 2. requset format 관련 세부 사항

* 1
 - /user [JOSN]

          {
              "name" : "jing",
              "password" : "1234",
              "hint_Q" : "3",
             "hint_A" : "cat",
              "job" : "woman",
              "smoking" : "kk"
          }


### 3. response format 관련 세부 사항

* 2
  - /user/join
  - [user_form.html](https://github.com/baecheese/eungjing/blob/master/templates/user_form.html)
 

* 3
  - /user/login
  - True -> [eungalog.html](https://github.com/baecheese/eungjing/blob/master/templates/eungalog.html)

* 4
  - /user/<string:user_name>
      → user_dao.find_user
  - [userDao.py](https://github.com/baecheese/eungjing/blob/master/repository/userDao.py)