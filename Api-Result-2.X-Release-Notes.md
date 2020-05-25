## 实体类

提供了满足各场景使用的实体类，如下：

### ResultModel

这个类是基础实体类，有如下属性：

success：返回结果标识，是一个布尔值，true / false（成功 / 失败）

message：描述信息，错误时，可以在这里填写错误的详细信息

data：数据，是一个泛型，可以是数组或者对象等等，成功并且需要返回数据时，才有该参数



### ApiResultModel

结构关系如下：

```
 ResultModel
 └── ApiResultModel
```

在这个类里面增加了 `code` 属性，也是一个泛型，你可以自定义你的返回码类型，可以是整数，或者字符串。



### PageResultModel 

结构关系如下：

```
 ResultModel
 └── PageResultModel
```

这个类主要主要分页返回结果，所以，增加了以下属性：

total：数据总条数，Long型

size：每页条数，整数

pages：总页数，Long型

current：当前页，Long型



## Helper工具类

帮助我们操作实体类，具体有哪些helper呢？如下：



### ResultHelper

ResultHelper是与ResultModel对应的



- #### success(String message)

成功，携带描述信息



- #### success(String message, T data)

成功，携带描述信息和数据



- #### error(String message)

错误，携带详细的描述信息



### ApiResultHelper

ApiResultHelper是与ApiResultModel对应的



- #### success(S code, String message)

成功，携带返回码和描述信息



- #### success(S code, String message, T data)

成功，携带返回码、描述信息和数据



- #### error(S code, String message)

错误，携带错误码和详细描述信息



### PageResultHelper

PageResultHelper是与PageResultModel对应的



- #### success(String message)

成功，携带描述信息



- #### success(String message, T data)

成功，携带描述信息和数据



- #### success(String message, T data, long total, int size, long pages, long current)

成功，携带描述信息、数据、总数、每页条数、总页数、当前页



- #### error(String message)

错误，携带详细的描述信息