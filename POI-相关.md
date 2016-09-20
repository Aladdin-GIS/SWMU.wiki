**1、获得查询的记录**  

请求地址:  api/Poi

请求方式:  get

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
| MPI_Name | string | POI 名称 |  |  
| MPI_Summary | string | POI 简介 |  |  
| MPI_Description | string | POI 详细介绍 |  |  
| MPI_Icon | string | POI 图标地址 |  | 
| MPI_Type | int | POI 类别，为 0 表示 全景 |  | 
| MPI_TypeText | string | POI 类别名称，如 全景，食堂 |  | 
| MPI_Order | int | 用于排序 |  | 
| ViewUrl | object[] | 表示当前 POI 类别的 POI 信息点 |  |

返回对象: ViewUrl 

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| Id | int | Key |  |  
| MVU_Url | string | 该信息点表示全景时，该值有效表示一个 url 地址 |  |  
| MVU_POIId | int | 关联 POI，表示父类 Id |  | 
| MVU_Name | string | POI 信息点名称 |  | 
| MVU_X | double | POI 信息点 X坐标 |  | 
| MVU_Y | double | POI 信息点 Y坐标 |  |
| MVU_Icon | string | POI 信息点 图标地址 |  |
| MVU_Remarks | string | 备注消息 |  |
| MVU_Type | int | POI 类别，为 0 表示 全景 |  |
| MVU_TypeText | string | POI 类别名称，如 全景，食堂 |  | 