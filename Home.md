# Upload

### 파일 업로드 api 입니다.

### POST: /upload
* PUT이 아닐까 생각했었지만, 클라우드 스토리지에 파일 업로드 하는 것은 파일이 대체되는 개념이 아니고, 클라이언트가 리소스의 URI를 몰라도 되기 때문에 POST로 결정했습니다. 또한, POST는 멱등이 아니라서, 서버가 TIMEOUT 등으로 정상 응답을 못주었을 때, 클라이언트가 같은 요청을 다시 할 수 있는데 이때, 이름 중복 방지하는 방식으로 해결할 수 있습니다.

### request
 필드 | 타입 | 필수 여부 | 설명
 --- | --- | --- | ---
 userId | String | 필수 | 파일이 업로드 될 때 유저 정보도 함께 전달 됩니다.
 
```jsonc
POST /upload HTTP/1.1
Host: localhost:8080 
Content-Type: multipart/form-data; boundary=-----XXX
Cookie: userId=seyeon
Content-Length: 10457 

-----XXX
Content-Disposition: form-data; name="userId"
seyeon

-----XXX
Content-Disposition: form-data; name="file1"; filename="IMG_20240706_223554_796.jpg"
Content-Type: image/jpeg

109238a9o0p3eqwokjasd09ou3oirjwoe9u34ouief... 
-----XXX--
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
Set-Cookie: userId=seyeon
Location: /upload/filename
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
* 같은 파일 이름이 업로드 된다면, 업로드 할 때 알림 보내기. 
 
ex) 이 위치에 같은 파일의 이름이 이미 있습니다. 기존 파일을 덮어씌우시겠습니까? 덮어쓰기, 건너뛰기, 이름 바꾸기, 취소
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

### DELETE: /filename

### request

```jsonc
DELETE /filename HTTP/1.1 
Host: localhost:8080
Cookie: userId=seyeon
```

### response
* 파일이 존재하는 경우
```jsonc
HTTP/1.1 204 No Content
Content-Type: application/json
Set-Cookie: userId=seyeon
Location: /filename
{
    "message": 파일이 정상적으로 삭제되었습니다.
}
```
* 파일이 존재하지 않는 경우
```jsonc
HTTP/1.1 404 Not Found
Content-Type: application/json 
Set-Cookie: userId=seyeon
Location: /filename
{
    "message": 파일이 존재하지 않습니다.
}
```

# Download

### 파일 다운로드 api 입니다.

### GET: /filename

### request
* 첫 번째 요청
```jsonc
GET /filename HTTP/1.1 
Host: localhost:8080
Cookie: userId=seyeon

```
* 두 번째 요청
```jsonc
GET /filename 
Cookie: userId=seyeon
If-None-Match: "aaaaaaaaaa"
```

### response
* 첫 번째 요청
```jsonc
HTTP/1.1 200 OK 
Content-Type: image/jpeg
Set-Cookie: userId=seyeon
cache-control: max-age=60 
ETag: "aaaaaaaaaa" 
Content-Length: 34012

lkj123kljoiasudlkjaweioluywlnfdo912u34ljko98udjklasl
kjdfl;qkawj9;o4ruawsldkal;skdjfa;ow9ejkl3123123
```
* 두 번째 요청(데이터가 이미 있을 때)
```jsonc
HTTP/1.1 304 Not Modified
Content-Type: image/jpeg 
Set-Cookie: userId=seyeon
cache-control: max-age=60 
ETag: "aaaaaaaaaa" 
Content-Length: 34012
```

* 다른 접근자가 파일 다운로드를 시도했을 때
```jsonc
HTTP/1.1 403 Forbidden 
Content-Type: image/jpeg
Set-Cookie: userId=soyeon 
cache-control: max-age=60 
ETag: "aaaaaaaaaa" 
Content-Length: 34012
죄송합니다. 리소스에 대한 권한이 없습니다.
```