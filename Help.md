[English](#english) / [中文](#中文)

## English

### How to send a danmu message

Creek has internally implemented a simple danmu service **in the Local Area Network**, which supports accepting and saving danmu data, and is bind to the `9508` port by default. If you don't want to troublesome [a self-built danmu service](#how-to-self-build-the-danmu-service), you can select "Enable local service" in "Preferences" -> "Services" to support users to send danmu in the Local Area Network.

In the "Enable Local Service" mode, users can send danmu messages by accessing the interface `http://{ip}:{port}/?msg=${msg}`. However, it should be noted that the local service can only work well within the Local Area Network (LAN). If users need to send danmu messages through the Wide Area Network (WAN), you need to build a danmu service by yourself that can be accessed in the WAN.

The working model of the local service is as follows:

```text
+----------LAN---------+
| +-------Creek------+ |
| |   +---------+    | |
| |   | Display |    | |
| |   +---------+    | |
L |    ^ ^ ^ ^ ^     | L
A | +--------------+ | A
N | | Local Server | | N
| | +--------------+ | |
| +-------Creek------+ |
|     ^         ^      |
|     | OK      | Fail |
|     User      |      |
+----------LAN--+------+
                |
                User
```

In the "Disable local service" mode, that is, when using the remote self-built danmu service, the user needs to push the danmu data in accordance with the specifications of the self-built service.

### How to self-build the danmu service

Sending danmu messages by users and getting danmu messages by Creek is a typical scenario of "(multi) producer-(single) consumer" mode. Considering the simplicity of the self-built danmu service, it is a convention to use HTTP/HTTPS protocol in the communication process of "User - Danmu Service - Creek" instead of other protocols such as WebSocket or customized based on TCP.

First, the self-built danmu service needs to **provide an interface for pushing danmu messages**. Normally, this interface should use POST method, but considering simplicity in scenarios such as Webhook, using GET method is also acceptable. This interface is provided for users, it can be packaged into a nice HTML page or a more convenient IM robot.

Second, the self-built danmu service needs to **provide an interface for obtaining danmu messages**. Creek obtains the danmu data using the HTTP rotation training scheme based on the "pull mode", and the rotation interval is 1 second. You need to ensure that the danmu messages will not be lost or be duplicate consumed, and you need to configure the URL address of this interface in "Preferences" -> "Services" -> "Remote Service URL".

When obtaining danmu data, it is a convention to use HTTP Status 2xx indicates that the request is successful, and use HTTP Header `Content-Type: application/json` indicates that JSON type is returned. The format of HTTP Response Body fields are as follows:

```json
[
  {"msg": "How are you"},
  {"msg": "I am fine, thank you, and you"},
  {"msg": "Me too"}
]
```

### How to switch the danmu output device (such as Display or Projector)

## 中文

### 如何发送一条弹幕消息

Creek 内部实现了一个 **基于局域网** 的简易弹幕服务，支持弹幕数据的接收和存储，默认绑定 `9508` 端口。当您不希望大费周章地 [自建弹幕服务](#如何自建弹幕服务) 时，可以在「偏好设置」->「服务」中勾选「启用本地服务」，即可支持用户在局域网内发送弹幕。

在「启用本地服务」模式下，用户通过访问 `http://{ip}:{port}/?msg=${msg}` 接口，便可发送弹幕消息。但需要注意，本地服务只能在局域网（LAN）内正常工作，如果用户需要通过广域网（WAN）来发送弹幕消息，则需要您自行搭建可在广域网中访问的弹幕服务。

本地服务的工作模式如下所示：

```text
+----------LAN---------+
| +-------Creek------+ |
| |   +---------+    | |
| |   | Display |    | |
| |   +---------+    | |
L |    ^ ^ ^ ^ ^     | L
A | +--------------+ | A
N | | Local Server | | N
| | +--------------+ | |
| +-------Creek------+ |
|     ^         ^      |
|     | OK      | Fail |
|     User      |      |
+----------LAN--+------+
                |
                User
```

当「禁用本地服务」模式下，即使用远程的自建弹幕服务时，用户需要按照自建服务的规范来推送弹幕数据。

### 如何自建弹幕服务

用户发送弹幕消息和 Creek 获取弹幕消息是一个典型的「（多）生产者 - （单）消费者」模式的场景。考虑到自建弹幕服务的简单性，约定在「用户 - 弹幕服务 - Creek」通讯过程中均使用 HTTP/HTTPS 协议，而不是其它诸如 WebSocket 或者基于 TCP 定制的协议。

首先，自建弹幕服务需要 **提供一个推送弹幕消息的接口**。规范地来说，这个接口需要使用 POST 方法，但是考虑到在 Webhook 等场景下的简单性，使用 GET 方法也是可行的。这个接口是为用户提供的，它可以被包装成一个好看的 HTML 页面或者是更加方便的 IM 机器人。

其次，自建弹幕服务需要 **提供一个获取弹幕消息的接口**。Creek 在获取弹幕数据时，采用基于「拉模式」的 HTTP 轮训方案，轮训间隔时间是 1 秒。您需要保证弹幕消息不会被丢失和被重复消费，并且需要在「偏好设置」->「服务」->「远程服务 URL」中配置这个接口的 URL 地址。

在获取弹幕数据时，约定以 HTTP Status 2xx 表示请求成功，以 HTTP Header `Content-Type: application/json` 表示返回 JSON 数据，HTTP Response Body 字段格式如下：

```json
[
  {"msg": "How are you"},
  {"msg": "I am fine, thank you, and you"},
  {"msg": "Me too"}
]
```

### 如何切换弹幕输出设备（例如显示器或者投影仪）