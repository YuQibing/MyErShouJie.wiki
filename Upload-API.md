#URL#
http://localhost:8080/upload
#支持格式#
JSON
#HTTP请求方式#
POST
#访问授权限制#
访问级别：普通接口
频次限制：是
#请求参数#
|字段            | 必选          | 类型  | 说明 |
| ------------- |:-------------:| -----:| ----:|
| title         | true          | String| 填写商品名称 |
| type          | true          |   int | 商品类型     |
| price         | true          | double| 商品价格     |
| img           | true          | file[]| 商品图片     |
| description   | ture          | String| 商品描述     | 
| longitude     | false         | double| 地点经度     | 
| description   | false         | double| 地点纬度     |     
#调用样例及调试工具#
Postman
#返回结果#
```[
  {
    "id": 1,
    "title": "phone",
    "type": 1,
    "image_urls": "{\"ImageUrls\": [{\"ImageUrl\": \"/dataimages/d88ba76a40e343dd90bc4a53fb7ab459.jpg\"}, {\"ImageUrl\": \"/dataimages/6dc5bb6e52aa402b85f07238881814df.jpg\"}]}",
    "price": 500,
    "description": "iphone",
    "liked": 0,
    "time": 1486180288000,
    "longitude": 11,
    "latitude": 12
  },
  {
    "id": 2,
    "title": "phone",
    "type": 1,
    "image_urls": "{\"ImageUrls\": [{\"ImageUrl\": \"/dataimages/387f06930e834502a24bf0ba39866db9.jpg\"}, {\"ImageUrl\": \"/dataimages/52aba7d53d5d49b982355641a52cae29.jpg\"}]}",
    "price": 500,
    "description": "iphone",
    "liked": 0,
    "time": 1486180417000,
    "longitude": 0,
    "latitude": 0
  }
]```