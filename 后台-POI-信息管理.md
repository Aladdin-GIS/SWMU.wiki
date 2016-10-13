**1、获得所有非全景类型的POI信息列表信息**  

请求地址:  api/Concat/PoiChild/P

请求方式:  get

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| page | int | 页码 |  |  
| paegSize | int | 每一页的数据大小 |  |  
| key | string | 搜索关键词，匹配 POI 名称 |  | 
| type | int | POI 的类型 |  |  

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |  

返回对象: object

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| Id | int | Key |  |  
| MVU_Name | string | POI 名称 |  |  
| MVU_Type | int | POI 类别 |  |  
| TypeText | string | POI 类别文本 |  | 