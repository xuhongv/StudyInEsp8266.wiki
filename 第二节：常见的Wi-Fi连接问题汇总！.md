
***

## 第二节：常见的Wi-Fi连接问题汇总！


***

- 1：为什么上次已经一键配网了，下次重启的时候，却没有自动连接路由器`AP`热点？

> 因为`esp8266`在上电后，会自动从`flash`中读取是否有保存`AP`热点的名字和密码，如果有就会去连接！！！但是还有一点就是必须就是要开启`station`基站模式！代码如下：
 ```
     wifi_set_opmode(STATION_MODE); //设置为station模式
     wifi_set_event_handler_cb(wifi_event_handler_cb); //设置wifi监听事件
     wifi_station_set_auto_connect(true); //自动连接，保存在flash
```

