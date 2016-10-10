**1、获得查询的记录，本次请求会返回所有 POI 类型信息，包括 POI 信息点的数据**  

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

 

**2、分页获得 POI 信息点记录**  

请求地址:  api/PoiChild/{pageIndex}/{limit}

          api/PoiChild/{pageIndex}/{limit}?key=XXXX
   
请求方式:  get

请求示例:  api/PoiChild/1/10

          api/PoiChild/1/10?key=hello

Desc: {pageIndex},{limit} 为参数，值必须为 int 类型，pageIndex参数值不能少于1, limit 参数不能小于1,参数 key 为搜索关键词，不需要使用第一个地址即可，

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| pageIndex | int | 本次请求的页码 |  |  
| limit | int| 本次请求数据大小 |  |  
| key | string | POI名称的模糊匹配 |  |  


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
| MVU_Url | string | 该信息点表示全景时，该值有效表示一个 url 地址 |  |  
| MVU_POIId | int | 关联 POI，表示父类 Id |  | 
| MVU_Name | string | POI 信息点名称 |  | 
| MVU_X | double | POI 信息点 X坐标 |  | 
| MVU_Y | double | POI 信息点 Y坐标 |  |
| MVU_Icon | string | POI 信息点 图标地址 |  |
| MVU_Remarks | string | 备注消息 |  |
| MVU_Type | int | POI 类别，为 0 表示 全景 |  |
| MVU_TypeText | string | POI 类别名称，如 全景，食堂 |  | 


**3、获取 POI 类型数据，本次请求不会返回对象包括的子对象 POI 信息点的数据**

请求地址:  api/Poi/Type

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

**4、根据 POI 的主键key获取对应的该对象的 POI 信息点的数据**

请求地址:  api/Poi/Type/{id}

请求方式:  get

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| id | int | 要查询的POI 的主键key |  |  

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
| MVU_Url | string | 该信息点表示全景时，该值有效表示一个 url 地址 |  |  
| MVU_POIId | int | 关联 POI，表示父类 Id |  | 
| MVU_Name | string | POI 信息点名称 |  | 
| MVU_X | double | POI 信息点 X坐标 |  | 
| MVU_Y | double | POI 信息点 Y坐标 |  |
| MVU_Icon | string | POI 信息点 图标地址 |  |
| MVU_Remarks | string | 备注消息 |  |
| MVU_Type | int | POI 类别，为 0 表示 全景 |  |
| MVU_TypeText | string | POI 类别名称，如 全景，食堂 |  | 

**5、根据 POI 的主键key和当前屏幕坐标获取对应的该对象的 POI 信息点的数据**

请求地址:  api/Poi/Type/{id}?minX={minX}&minY={minY}&maxX={maxX}&maxY={maxY}

请求方式:  get

输入：  4个坐标构成一个对角线坐标

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| id | int | 要查询的POI 的主键key |  |  
| minX | double |  |  |  
| minY | double |  |  |  
| maxX | double  |  |  | 
| maxY | double  |  |  |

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
| MVU_Url | string | 该信息点表示全景时，该值有效表示一个 url 地址 |  |  
| MVU_POIId | int | 关联 POI，表示父类 Id |  | 
| MVU_Name | string | POI 信息点名称 |  | 
| MVU_X | double | POI 信息点 X坐标 |  | 
| MVU_Y | double | POI 信息点 Y坐标 |  |
| MVU_Icon | string | POI 信息点 图标地址 |  |
| MVU_Remarks | string | 备注消息 |  |
| MVU_Type | int | POI 类别，为 0 表示 全景 |  |
| MVU_TypeText | string | POI 类别名称，如 全景，食堂 |  | 