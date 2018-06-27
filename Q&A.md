##### Q:无法加载静态资源？
A:屏蔽application.yml中的 spring.resources.add-mappings: flase 即可，该属性解释为不加载默认的资源处理。


##### Q:设置是否跨域
A:修改application.yml中的 server.allowed-cross-domain 属性,true 为允许跨域; false 为禁止跨域。
