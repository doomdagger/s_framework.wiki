s_framework的WebSocket模块效仿了[socket.io](http://socket.io/)的API设计，采用了事件驱动的基本模型。基于这个模型，可以快速的编写出一个基于WebSocket的即时通信系统，但不仅限于即时通信系统，you can do more with that.

###结构

WebSocket模块均位于`com.hg.ecommerce.websocket`包下，包结构如下:
```
ConnectionHub.java
WebSocketEventDrivenHandler.java

exception
-- BadMessageException.java
-- NoGenericSuperInterfaceException.java

handler
-- MessageHandler.java

support
-- BasicType.java
-- Socket.java
-- SocketErrorPayload.java
-- SocketEventListener.java
-- SocketMessage.java

```

* **ConnectionHub.java** : 这里缓存了连接到当前服务器的所有WebSocket活跃连接，这些连接都被封装为了Socket对象，并使用了唯一的SessionId与他们一一对应起来，为了便于开发者使用，提供了额外的Binding功能，也就是说，除了使用sessionId来标识一个Socket连接外，开发者还可以使用自己的标识规则来标识一个Socket连接。

* **WebSocketEventDrivenHandler.java** : 这是一个抽象类，继承了Spring给提供的Handler类，改写以提供事件响应机制。开发者所写的全部handler类都应该继承自此类。
* **exception** : 异常类存放包。
* **BadMessageException.java** : Message无法被序列化或反序列化时抛出此异常，应保证前后端对象的字段名称完全一致来避免异常抛出。
* **NoGenericSuperInterfaceException.java** : 用户自行编写全部的SocketEventListener匿名类均应该泛型化，标识了此监听器consume的消息为何种类型对象。
* **handler** : handler包，开发者应将自己编写的handler包放于此处，以便Spring扫描到注册handler为一个Spring bean。
* **MessageHandler.java** : 一个demo handler，开发者可以作为参考。
* **support.java** : 支持包。
* **BasicType.java** : 略。
* **Socket.java** : Socket类，开发者仅需知道Socket的核心API即可。
* **SocketErrorPayload.java** : 当异常抛出时， sever端会触发client端的error事件，此类的对象会以消息的形式仍回前端。
* **SocketEventListener.java** : 监听器接口，注册服务器端事件时用户需要编写此类的匿名类以提供事件响应逻辑。
* **SocketMessage.java** : 略。

