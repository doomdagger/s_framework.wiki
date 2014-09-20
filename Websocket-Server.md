s_framework的WebSocket模块效仿了[socket.io](http://socket.io/)的API设计，采用了事件驱动的基本模型。基于这个模型，可以快速的编写出一个基于WebSocket的即时通信系统，但不仅限于即时通信系统，you can do more with that.

### 结构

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


### API

正如上述所说，开发者需要做的仅仅是继承`WebSocketEventDrivenHandler`类，实现`onConnection`方法，编写自己的handler，下面给出`MessageHandler`事例的代码。
> MessageHandler.java

```java
@Component("messageHandler")
public class MessageHandler extends WebSocketEventDrivenHandler{

	/**
	 * 使用此方法注册事件，并执行连接建立后的部分逻辑
	 * @throws IOException 
	 * @throws BadMessageException 
	 */
	@Override
	public void onConnection(final Socket socket) {  
		
		socket.broadcast("online", "有人比如说我上线了");
		
		socket.on("say", new SocketEventListener<String>() {
			@Override
			public void actionPerformed(String message) {
				System.out.println(message);
				
				socket.emit("say", "do not say anything");
			}
		});
		
		socket.on("yell", new SocketEventListener<String>() {

			@Override
			public void actionPerformed(String message) {
				System.out.println(message);
				
				SysSetting setting = new SysSetting();
				setting.setPropId(1234);
				setting.setPropKey("嘿嘿");
				setting.setPropValue("good");
				setting.setRemark("This is the remark field");
				setting.setCreatetime(new Date());
				socket.emit("say", setting);
			}
		});
		
		socket.on("area", new SocketEventListener<SysSetting>() {

			@Override
			public void actionPerformed(SysSetting message) {
				System.out.println(message.toJSON());
			}
		});
		
	}
		
}
```
`onConnection`方法会在客户端连接服务器时调用，开发者所需要做的就是在这个方法里，利用传入的Socket对象，注册事件，提供事件响应逻辑。如果想要在客户端与服务器端建立连接后立刻执行操作，也可以直接写在此方法中，上面事例的第一行的`socket.broadcast()`调用就会在客户端与服务器端建立连接后，立刻向除了此Socket本身外的全部活跃Socket触发事件`online`，并附加上消息字符串。

#### 触发事件

> 有三种方法触发事件:

```java
socket.emit("anything", anyObject); //仅触发此Socket的名为'anything'的事件，并附带上消息对象`anyObject`，消息名可以为任何字符串，消息内容可以为任何类型的实体对象。

socket.broadcast("anything", anyObject); //与上面的方法不同，此方法触发除了当前Socket外的全部其他活跃Socket的'anyting'事件，并附带上消息对象`anyObject`，消息名可以为任何字符串，消息内容可以为任何类型的实体对象。

ConnectionHub.emit("anything", anyObject); //触发全部活跃Socket(注意：是全部)的'anyting'事件，并附带上消息对象`anyObject`，消息名可以为任何字符串，消息内容可以为任何类型的实体对象。
```

#### 响应事件

> 直接调用Socket的on方法，可以为Socket注册响应事件的监听器，同一个事件可以注册多个监听器，但是！！**同一事件的全部监听器接收的消息对象类型必须一致，这在逻辑上说的通，而且对于框架来说，也是必须的**

```java
socket.on("say", new SocketEventListener<String>() { //为say事件注册监听器，消息对象类型为String
	@Override
	public void actionPerformed(String message) {
		System.out.println(message);
				
		socket.emit("say", "do not say anything");
	}
});
```

#### ConnectionHub对象

>为了方便开发者开发各种形式的应用，ConnectionHub支持开发者为每个Socket对象绑定一个额外的id，比如说，开发者可能会想使用user id来标识一个Socket对象，以方便根据user id而不是无意义的session id来获取某个Socket对象。事例如下：

```java
@Override
public void onConnection(final Socket socket) {
    
    socket.emit("ready", true);

    socket.on("signin", new SocketEventListener<User>() {
	@Override
	public void actionPerformed(User user) {
		if(userService.checkUser(user)) {
                       //ConnectionHub.bindSocket(String sessionId, String userId)
                       ConnectionHub.bindSocket(socket.getSessionId, user.getId);
                                      
                       socket.setAttribute("userId", user.getId); //set attribute on socket for caching
                 }
	}
    });    

    socket.on("say", new SocketEventListener<Message>() {
	@Override
	public void actionPerformed(Message message) {
             //this method receive an array of String or just a single String, which indicate a user identifier
             List<Socket> sockets = ConnectionHub.getSocketsViaBinding(message.getToUserIds()); 
             for(Socket socket : sockets) socket.emit("system", socket.getAttribute("userId")+"is online");

             List<String> offlineUserIds = ConnectionHub.getOfflineBindings(message.getToUserIds());
                                
             messageService.addMessageToUserByIds(offlineUserIds); //save offline messages to database for offline users
	}

    });
    
}
```

### For Client Side Wiki, Click [Here](https://github.com/doomdagger/MyWebsocket/blob/master/README.md) :)
