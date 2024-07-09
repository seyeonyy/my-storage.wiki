# Upload

### 파일 업로드 api 입니다.

### POST: /upload
### request
 필드 | 타입 | 필수 여부 | 설명
 --- | --- | --- | ---
 userId | String | 필수 | 파일이 업로드 될 때 유저 정보도 함께 전달 됩니다.
 fileName | String | 필수 | 업로드 되는 파일 이름 입니다.

```jsonc
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW  

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="userId"
seyeon

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="fileName"
IMG_20240706_223554_796.jpg

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="fileDescription"

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="IMG_20240706_223554_796.jpg"
Content-Type: image/jpeg

[binary file data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### response
 필드 | 타입 | 필수 여부 | 설명
 --- | --- | --- | ---
 fileUrl | String | 필수 | 파일이 업로드 될 때 필요한 URL 입니다.
 fileDescription | String | 선택 | 업로드 되는 파일 설명입니다.
 + fileDescription에 종류, 위치, 크기, 업로드 날짜, 수정한 날짜 포함 

```jsonc
HTTP/1.1 201 Created 
Content-Type: application/json 
Location: /upload/100 
{   "message": "파일이 정상적으로 업로드되었습니다.",
    "fileUrl": "http://naver.me/xq3rZXIH",
    "fileDescription": {
        "fileType": "jpg",
        "fileLocation": "/자동올리기/",
        "fileSize": 1587485,
        "uploadDate": "2024. 07. 07. 오전 03:01",
        "modifiedDate": "2024. 07. 06. 오후 10:35"
    }
}
```

### 상태 코드
* 2xx (Successful): 요청 정상 처리
* 3xx (Redirection): 요청을 완료하려면 추가 행동이 필요
* 4xx (Client Error): 클라이언트 오류, 잘못된 문법등으로 서버가 요청을 수행할 수 없음
* 5xx (Server Error): 서버 오류, 서버가 정상 요청을 처리하지 못함

### **파일 업로드 할 때 파일 이름이 같은 게 있다면, 기존 파일이 덮어씌워질 수 있습니다.**
 *  ### 해결책
   1.  숫자 붙여서 중복 방지
       * 이미 name이라는 파일이 있다면, 다른 name 파일을 올릴 때 name(1)이라는 파일 이름을 만들어서 중복을 방지합니다.
   2.  UUID 방식
       * UUID 방식은 고유식별자 방식으로, 중복될 확률이 희박합니다. UUID 방식으로 파일에 랜덤 이름을 붙여서 중복을 방지합니다. 
   3. timestamp
      * 파일명에 업로드 시간을 올려서 중복을 방지합니다.
 *  세가지 방법 중에 어떤 게 좋을지 고민 중..

# Delete

### 파일 삭제 api 입니다.

