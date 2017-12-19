#CRFServer 接口使用说明

##1.接口说明
###	CRFServer是为文本做情感、实体标签识别的服务提供者。使用Http协议，Json数据格式和调用者交互。

## 2.服务接口说明

| 服务名称         | textEmotionTag                           |      |
| ------------ | ---------------------------------------- | ---- |
| 协议           | HTTP（POST）                               |      |
| 请求路径         | http://127.0.0.1:8000/CRFTag/textEmotionTag |      |
| content-type | application/json                         |      |
| charset      | UTF-8                                    |      |

```
##数据请求报文(requestData)格式：
{
  "reqDatas":[
    "这个冰箱很好，快递很给力！",
    "这个冰箱很好，快递很给力！"
  ]
  "modelPath":"xxx",    #默认路径实在工程的模型文件夹下面:projectRoot-->crf-->model 文件夹
  "modelName":"xxx"     #默认的模型名称为:model
}
```

```
##应答报文数据(responseData)格式：
{
  "result":true,
  "errorMsg":"",
  "respDatas":[
    {
      "tokens":["这个","冰箱","很好","快递","很","给力"],
      "lables":["BI","BI","BI","BI","BI","BI"，"BI"]
    },
    {
      "tokens":["这个","冰箱","很好","快递","很","给力"],
      "lables":["BI","BI","BI","BI","BI","BI"，"BI"]
    }
  ]
}

##参数说明：
"result":表示服务端处理结果.true:处理成功。false:处理失败或者异常。
"errorMsg":服务端处理失败的原因说明。
"respDatas":应答数据。文本处理的结果。
"tokens":服务端针对一句评论分词的token。
"lables":CRF为每一个词做的标签。具体的标签的值可以参考标签字典。这个例子中的只是做了示例。
```

## 内部组件CRFPP调用接口说明:
```
###接口文件:crfppResult.py
###接口名称:crfppresult.crfpptest
###接口参数说明:
     1.datas:需要打标签的文档列表。
     2.context:上下文参数
         +---modelPath:指定模型路径
         +---modelName:模型文件名

```

###123