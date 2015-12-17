### 1. 유저 API 관련 정보

| * |  uri  | http method | request format | response format | requires authentication |          
|:---| ---- | ----------- | -------------- | ---------------| ----------- |
| 1 | /eungalog  |  POST   | JOSN  | jsonify(eungalog.__dict__) | YES | 
| 2 | /user/<string:user_name>/eungalog  | GET | - | jsonify(eungalog.__dict__) | NO   |
| 3 | /eungalog | GET | application/json | eungalog.html | YES ||


### 2. requset format 관련 세부 사항

* 1
 - /eungalog [JOSN]

          {

              "weather" : "4"
              , "size" : "1"
              , "feature" : "5"
              , "satisfaction" : "4"
              , "user_name" : "cheese"

          }


### 3. response format 관련 세부 사항

* 1, 2
  -  /eungalog
  -  /user/<string:user_name>/eungalog

  - [eungalog.py](https://github.com/baecheese/eungjing/blob/master/model/eungalog.py)


* 3
  - /eungalog
  - [eungalog.py](https://github.com/baecheese/eungjing/blob/master/templates/eungalog.html)

