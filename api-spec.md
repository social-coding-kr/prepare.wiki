# MAP 관련
## map상의 CCTV 정보 가져오기
* url: /map/cctvs
* method: GET
* parameters(논의되지 않음, 임의로 적음)
 * latitude: number, required
 * longitude: number, required
 * radius: number, required
* success response example
```
{
   "cctvs":[
      {
         "cctvId":10,
         "latitude":37.4812,
         "longitude":126.952514,
      },
      {
         "cctvId":11,
         "latitude":37.478216,
         "longitude":126.951527,
      }
   ],
   "status":"SUCCESS"
}
```
* fail response example
```
{
   "status":"FAILURE",
   "errorCode":400,
   "errorMessage":"error message"
}
```


# CCTV 세부 정보
## CCTV 한 대의 정보 가져오기
* url: /cctv/{id}
* method: GET
* parameters: 없음(위 {id} 부분에  CCTV ID 입력)
* success response example
```
{
   "status":"SUCCESS",
   "cctv":{
      "cctvId":1,
      "address":"adsf",
      "cctvImage":"http://noimage",
      "noticeImage":"http://image",
      "purpose":"UNKNOWN",
      "source":"BOROUGH"
   },
   "comment":{
      "nextRequestCommentId":10,
      "comments":[
         {
            "commentId":15,
            "userId":"jokie",
            "contents":"hello world2",
            "createdAt":1438878279000
         },
         {
            "commentId":14,
            "userId":"jokie",
            "contents":"hello world",
            "createdAt":1438878252000
         },
         {
            "commentId":13,
            "userId":"a",
            "contents":"13",
            "createdAt":1438614605000
         },
         {
            "commentId":12,
            "userId":"a",
            "contents":"12",
            "createdAt":1438614605000
         },
         {
            "commentId":11,
            "userId":"a",
            "contents":"11",
            "createdAt":1438614605000
         }
      ]
   }
}
```
* fail response
```
{
   "status":"FAILURE",
   "errorCode":400,
   "errorMessage":"error message"
}
```

## CCTV comment 가져오기
* url: /cctv/{id}/comments
* method: GET
* parameters
 1. `page`, number, required
* success response
```
{ status: "SUCCESS", cctv: [ information about cctv ] }
```
* fail response
```
{
   "status":"FAILURE",
   "errorCode":400,
   "errorMessage":"error message"
}
```


# CCTV 등록
## CCTV validation 데이터 요청
* url: /cctv/validate
* method: GET
* parameters
 1. `latitude`, number, required
 2. `longitude`, number, required
* success response
```
{ status: "SUCCESS", cctvs: [ information about related cctvs ] }
```
* fail response
```
{
   "status":"FAILURE",
   "errorCode":400,
   "errorMessage":"error message"
}
```