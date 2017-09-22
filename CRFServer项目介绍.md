# `CRFServer`简介
## 1.概述

  `CRFServer`是使用`BaseHTTPServer`为基础组件，开发的一个Http服务器，主要使用CRF模型来对(短)文本进行情感识别和实体识别，其中情感词和实体类型均以平台自定义个情感、实体标签词典为依据，目前该词典只针对手机行业做了设计和实现，主要包括屏幕、CPU、性能等指标的识别。`CRFServer`以一条或者多条评论数据作为输入，针对这些评论做简单的分词，并针对每个词做相关标签的预测，最终将预测的结果返回给调用方，完成整个标记过程。

## 2.服务的停止和启动
* 目录结果说明:

  ```
  ##目录结构说明
  --+工程跟路径(crf)
    +--model:系统自带模型存放目录
    +--dict:分词词典目录
    +--....(其他的文件暂时不做说明)
    +--crfserver
      +--baseutils:基础工具包
      +--log:日志文件输出目录
      +--logcfg:日志配置文件目录
        +--logfile.conf:默认日志配置文件，主要有控制台日志和文件日志两种日志，启动时候可以使用--filelog					     来启用文件日志，默认是控制台日志。
      +--CRFHandler:http请求处理器，在这个文件里面完成对请求的处理，请求报文的解析，相关功能的调用，应答报					  文的生成，以及发送应答报文，完成整个服务。
      +--CRFTaggerServer:针对BaseHTTPServer做简单的封装，以类的形式对外提供非常简单的http服务器实例化						   工程。
      +--MyCommonutils：工程初始话工具类，包括定位工程跟路径，初始化日志等。
      +--servermaster:服务启动入口类，接受命令行参数，根据参数指定的配置项启动服务。
  ```

* 启动服务:

  ```
  ##进入到服务启动入口类目录下(如果从其他位置启动，下面中的路径一定要替换成该启动类的绝对路径) params:表示额外的参数，在下面会详细讨论
  nohup python servermaster.py [--params] > crfserver.log 2>&1 &
  或者
  nohup python servermaster.py [--params]> /dev/null 2>&1 &

  #参数帮助：
  通过 servermaster.py -h 命令来获取参数说明文档，里面介绍了所有可以个性化配置的参数

  #通过参数binding host对外提供服务:
  通过-b127.0.0.1 或者 --bind=127.0.0.1 来绑定服务到指定的网卡(IP)

  #指定端口:
  通过:--port参数将socke绑定到指定的端口。建议该端口号大于5000。如果没有指定该参数，默认端口号是8000

  #日志控制:
  通过:--filelog参数来启用文件日志，程序默认将日志信息输出到标准输出，可以通过该参数来启动文件日志。如果不指     定该参数，则默认是输出到标准输出设备。

  #指定日志配置文件:
  通过:--logcfg=xxx.xx 或者 -l xxx.xx 来制定个性化的日志配置文件，建议将日志配置文件放置于logcfg目录下。

  #启动命令示例:
  nohup python servermaster.py --filelog -b 192.168.0.25 -p 8080 > /dev/null 2>&1 &
  ```



  ## 3.使用nohup命令后台启动`CRFServer`

  ```
  #使用nohup命令
  nohup python servermaster.py --filelog -b 192.168.0.25 -p 8000 > /dev/null 2>&1 &
  ```