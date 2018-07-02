##### Q:无法加载静态资源？
A:屏蔽application.yml中的 spring.resources.add-mappings: flase 即可，该属性解释为不加载默认的资源处理。

##### Q:设置是否跨域
A:修改application.yml中的 server.allowed-cross-domain 属性,true 为允许跨域; false 为禁止跨域。

##### Q:MYSQL时间异常转换为null/时区异常/自动重连/查询乱码
A:jdbc:mysql://ip:port/dateabse?zeroDateTimeBehavior=convertToNull& serverTimezone=UTC&autoReconnect=true&useUnicode=true&characterEncoding=utf-8
