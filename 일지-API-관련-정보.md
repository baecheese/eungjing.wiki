### 1. 일지 API 관련 정보

| * |  uri  | http method | request format** | response format | requires authentication |          
|:---| ---- | ----------- | -------------- | ---------------| ----------- |
| 1 | /user  |  POST   | JOSN  | string - **success** / **fail** | NO | 
| 2 | /user/join  | GET | - | user_form.html | NO   |
| 3 | /user/<string:user_name> | GET | userDao.py ↓ find_user | jsonify(user.__dict__) | YES | 
| 4 | /user/login | POST | - | True - **form_eungalog** / **False** | NO ||


** 표 수정중