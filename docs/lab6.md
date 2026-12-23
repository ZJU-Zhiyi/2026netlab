# Lab 6 基于 Socket 接口实现自定义协议通信

!!! warning "注意"
	实验报告提交 DDL 为 2026 年 12 月 27 日 23:59，请同学们留意。

    提交作业时请同时提交实验报告和源代码（可以只提交已修改的部分）。


## 1 引言

Lab 5 在课程框架中实现了 TCP 连接。本实验改用 Linux 内核提供的 TCP Socket 接口，从零编写一个支持多客户端的消息服务。沿用此前的虚拟机与课程仓库；客户端和服务端是两个独立程序，不依赖 Lab 5 的 `TCPConnection`。通过本实验，你将练习如何定义应用层消息、处理并发请求并验证通信结果。

本实验目标是掌握 Socket 编程接口，设计并实现基于 TCP 的客户端/服务端应用协议，并让服务端并发处理多个客户端。准备一台电脑或 Linux 虚拟机；本指南的代码和编译命令以 [Lab 2 配置的 Linux 环境](./lab2.md)及 `g++` 为准。Wireshark 可选，用于观察 TCP 通信；程序界面可采用命令行或简单窗口，以下命令与运行示例使用命令行。

## 2 回顾 Socket

在 Linux 中，应用程序通过套接字描述符操作通信端点。服务端用 `socket`、`bind` 和 `listen` 建立监听套接字；每次 `accept` 成功都会返回一个新的已连接套接字，用于与该客户端交换数据，原监听套接字继续接入其他客户端。客户端用 `connect` 连接服务端。双方通过 `send`、`recv` 读写已连接套接字，并在通信结束时释放资源。

![TCP Socket 客户端与服务端通信流程](./assets/lab6/socket-commu.jpg){ style="display:block; margin:0 auto; width:50%; height:auto;" }

回顾 Lab 2 的 Webget 和 Lab 4 中的 TCP 字节流：**一次 `send` 与一次 `recv` 不一一对应。** 一次接收可能只有一条消息的一部分，也可能包含多条消息。TCP 负责可靠、有序地传输字节，应用层协议负责标记每条消息的边界。

## 3 你的任务

### 3.1 任务总览

实现一个客户端和一个并发服务端。客户端通过菜单提供以下功能；服务端按应用层协议处理对应请求，并维护连接和在线客户端状态。

| 功能 | 客户端要求 | 服务端要求 |
| --- | --- | --- |
| 建立连接 | 输入服务端 IPv4 地址和端口并发起连接；完成应用层注册后显示分配的客户端 ID。 | 监听指定端口、接收 TCP 连接，并为注册成功的连接分配唯一客户端 ID。 |
| 查询时间 | 请求并显示服务端所在机器的当前时间。 | 返回服务端当前时间。 |
| 查询主机名 | 请求并显示服务端所在机器的主机名。 | 返回服务端主机名。 |
| 查询在线客户端 | 请求并显示在线客户端的 ID、IPv4 地址和客户端源端口。 | 返回当前已注册客户端的 ID、IPv4 地址和服务端观察到的源端口。 |
| 转发消息 | 输入目标客户端 ID 和一行消息；接收并显示服务端转发来的发送者 ID 与消息内容。 | 根据目标 ID 转发消息；目标不存在或转发失败时向发送方返回错误。 |
| 断开与退出 | 主动断开后可重新连接；退出时先结束当前连接，再退出程序。 | 处理主动断开、对端关闭和连接异常，并从在线列表移除失效连接。 |
| 并发通信 | 等待菜单输入时仍能接收并显示转发消息。 | 持续接入并发客户端，同时处理查询和消息转发；保护共享状态和并发写入。 |

客户端菜单文字、命令名称和日志样式可以自行设计。后文运行示例使用 `connect`、`time`、`name`、`list`、`message`、`disconnect` 和 `exit` 作为参考命令；若采用窗口界面，仍需提供表中列出的全部功能。

### 3.2 代码实现

#### 3.2.1 创建分支和源文件

沿用 [Lab 2 的 Linux 虚拟机环境](./lab2.md)，使用 `g++` 编译。进入课程代码仓库 `zju-comnet-labs-2026` 的根目录，运行 `git status --short`。如果还有前几次实验的未提交改动，先在原分支提交或备份，再创建本地分支：

```bash
git switch -c lab6-todo
mkdir -p client server
```

如果本地已创建过该分支，运行 `git switch lab6-todo` 继续已有实现。首次开始时，用编辑器新建以下文件：

| 文件 | 建议职责 |
| --- | --- |
| `client/client.cpp` | 编写客户端的 `main`，处理菜单、输入和命令分发。 |
| `client/func.cpp` | 实现连接、消息收发和断开；可新建 `client/func.h` 声明菜单代码需要调用的函数。 |
| `server/server.cpp` | 编写服务端的 `main`，处理监听、接入、请求响应及消息转发。 |

这些文件从空白开始编写，函数名和签名可以自行决定。下面的编译命令按这三个源文件编写；如果拆分了其他 `.cpp` 文件，将它们加入对应程序的编译命令。

#### 3.2.2 应用层协议

可采用下面的参考协议，也可自行设计。自定义协议需明确消息边界、各类消息的方向与字段、字符编码和错误处理，并通过同样的功能与并发测试。

参考协议采用固定长度的首部：

| 字段 | 大小 | 含义 |
| --- | --- | --- |
| 类型 | 1 字节 | 下表的数字编号，按单个字节编码。 |
| 负载长度 | 2 字节 | 无符号整数，按网络字节序编码，只计算负载字节数。 |
| 负载 | 0 至 65535 字节 | UTF-8 文本，可为空，末尾无需附加 `\0`。 |

例如，`TIME` 请求没有负载，编码为三个字节 `03 00 00`；响应按 UTF-8 编码后的字节数填写长度。发送前检查负载是否超出可表示的长度；若服务端无法在一条消息内返回完整结果，回复 `INVALID`。接收时先根据首部读出长度，再取出完整负载。

| 类型 | 客户端 → 服务端 | 服务端 → 客户端 |
| --- | --- | --- |
| `INVALID (0)` | — | 错误原因，例如目标不在线或请求格式错误。 |
| `CONNECT (1)` | 空负载；TCP 连接建立后的首条请求，用于注册。 | 回复本次连接分配的 ID，使用十进制字符串。 |
| `SIGNAL (2)` | — | 向目标客户端主动发送 `发送者ID$内容`。 |
| `TIME (3)` | 空负载。 | 服务端当前时间字符串。 |
| `NAME (4)` | 空负载。 | 服务端主机名。 |
| `LIST (5)` | 空负载。 | 每行一条 `ID$IPv4地址$端口`，多条记录以换行符分隔。端口为服务端看到的客户端源端口。 |
| `MESSAGE (6)` | `目标ID$内容`。 | 服务端成功向目标连接发送完整的转发消息后，向发送方回复空负载；目标不存在或转发失败时返回 `INVALID`。成功响应不保证接收端程序已经显示消息或目标用户已经阅读。 |
| `DISCONNECT (7)` | 空负载，请求结束本次连接。 | 无应用层回复，服务端清理该连接。 |

`MESSAGE` 和 `SIGNAL` 只在第一个 `$` 处分割，后续的 `$` 保留在消息内容中。例如，客户端 5 向客户端 4 发送 `4$hello`，服务端向客户端 4 转发的负载是 `5$hello`。未完成注册的连接不出现在在线列表中，也不能查询或发送消息；同一连接不重复分配 ID。对边界完整但格式、类型或状态不合法的请求，返回 `INVALID`。

#### 3.2.3 Socket 接口参考

使用系统头文件中的声明，例如 `<sys/socket.h>`、`<netinet/in.h>`、`<arpa/inet.h>` 和 `<unistd.h>`。

`sockaddr_in` 用于 IPv4，常用字段是 `sin_family`（填 `AF_INET`）、`sin_port`（网络字节序的端口）和 `sin_addr`（`in_addr` 类型的 IPv4 地址）。调用 `bind`、`connect` 或 `accept` 时，按接口要求传入 `sockaddr` 指针及对应的结构体长度。

下面两个片段说明地址字段如何填写。实际程序中，应检查每次调用的返回值，成功后再执行下一步。

**服务端：准备监听地址和接收对端地址**

```cpp
sockaddr_in local{};
local.sin_family = AF_INET;
local.sin_port = htons(port);  // port 为已校验的监听端口
local.sin_addr.s_addr = htonl(INADDR_LOOPBACK);

int listen_fd = socket(AF_INET, SOCK_STREAM, 0);
bind(listen_fd, reinterpret_cast<const sockaddr*>(&local), sizeof(local));
listen(listen_fd, backlog);

sockaddr_in peer{};
socklen_t peer_len = sizeof(peer);
int client_fd = accept(listen_fd, reinterpret_cast<sockaddr*>(&peer), &peer_len);
```

**客户端：准备目标地址并建立连接**

```cpp
sockaddr_in remote{};
remote.sin_family = AF_INET;
remote.sin_port = htons(port);
int converted = inet_pton(AF_INET, server_ip.c_str(), &remote.sin_addr);
// 只有 converted == 1 时，才使用该地址连接。
int fd = socket(AF_INET, SOCK_STREAM, 0);
int result = connect(fd, reinterpret_cast<const sockaddr*>(&remote), sizeof(remote));
```

| 操作 | 用法与检查 |
| --- | --- |
| 监听 | 用 `socket` 创建套接字，`bind` 绑定本地地址。示例绑定 `127.0.0.1`，适用于同机测试；`INADDR_ANY` 表示所有本地 IPv4 地址。`listen` 的 `backlog` 是等待接入的队列长度。 |
| 接入 | `accept` 返回的新描述符用于与该客户端通信。每次调用前初始化 `peer_len`；接入成功后，可用 `inet_ntop` 和 `ntohs` 转换对端 IPv4 地址和端口。 |
| 连接 | 客户端用 `inet_pton` 转换输入的 IPv4 地址，用 `connect` 连接指定端点。连接失败时释放本次创建的套接字。 |
| 发送 | 用 `send(fd, data, size, flags)` 发送字节。检查返回值，遇到部分发送时继续发送剩余字节。Linux 下可将 `flags` 设为 `MSG_NOSIGNAL`，避免向已断开的连接发送时因 `SIGPIPE` 导致进程退出；仍需根据返回值处理 `EPIPE` 等发送错误并清理对应连接。 |
| 接收 | 用 `recv(fd, buffer, capacity, flags)` 读取字节。返回正数时，只把实际收到的字节追加到缓冲区；依次取出完整消息，保留剩余字节。返回 `0` 表示对端的发送方向已结束；返回 `-1` 时检查错误原因。连接结束时剩余的残缺消息不应交给业务处理。 |
| 结束通信 | `shutdown(fd, SHUT_RDWR)` 用于停止连接的双向通信，可配合退出标志结束阻塞在接收上的线程；`close(fd)` 负责释放描述符。两者作用不同，需按线程生命周期安排调用顺序。 |

实现查询与并发功能时，还可以参考以下接口：

| 功能 | 接口与头文件 | 使用提示 |
| --- | --- | --- |
| 服务端时间 | `<time.h>` 中的 `time`、`localtime_r` 和 `strftime` | 取得当前时间，转换到本地时区并格式化为字符串；每次调用使用自己的 `tm` 对象和输出缓冲区，避免多个工作线程共享格式化结果。 |
| 服务端主机名 | `<unistd.h>` 中的 `gethostname` | 写入字符缓冲区，检查返回值并确保字符串以空字符结尾，再构造回复负载。 |
| 工作线程 | `<thread>` 中的 `std::thread` | 启动接收或连接处理函数。线程结束后调用 `join` 回收；采用 `detach` 时，保证线程引用的对象一直有效，不能继续引用已离开作用域的局部变量。 |
| 共享状态保护 | `<mutex>` 中的 `std::mutex` 和 `std::lock_guard` | 保护在线列表以及多个线程共同访问的连接状态；清楚区分需要保护的数据和可能阻塞的操作。 |

检查系统调用失败原因时可使用 `<cerrno>` 中的 `errno`；例如调用被信号中断并返回 `EINTR` 时，可按操作语义重试。

#### 3.2.4 客户端与服务端实现

可参考下面的函数划分组织代码；函数由你自行声明和实现：

| 函数示例 | 职责 |
| --- | --- |
| `ServerConnect`、`ServerDisconnect`、`ExitComm` | 客户端连接、断开和退出。 |
| `GetTime`、`GetName`、`ClientList`、`SendMessage` | 读取参数并构造相应请求。 |
| `SendPacket`、`Receive` | 统一发送消息，累计接收字节并解析完整消息。 |
| `BuildServer`、`RemoveClient` | 服务端监听接入，以及连接结束后的清理。 |

1. **先让一个客户端连通。** 服务端监听并接入客户端。客户端建立 TCP 连接后，发送应用层 `CONNECT` 请求；收到分配的 ID 后才开放查询和发消息功能。可先用 `CONNECT` 和 `TIME` 验证消息编码、完整发送和接收缓冲逻辑。
2. **补齐菜单和请求处理。** 在客户端读取命令和参数，构造对应的请求。可用 `SendPacket` 统一编码和发送，用独立的接收函数累计字节并取出完整消息。服务端按消息类型处理时间、主机名和在线列表。客户端的接收线程负责处理响应和 `SIGNAL`，让菜单等待输入时也能显示来信。
3. **支持多个客户端和消息转发。** 服务端为每个接入的连接启动工作线程，主线程继续接入新连接。注册成功后，将 ID、对端地址、端口与连接信息写入在线列表，保证在线 ID 不冲突。转发时根据目标 ID 查找连接，从当前连接确定发送者 ID；目标不存在时向发送者返回错误。
4. **处理断开与重连。** 客户端主动断开时发送 `DISCONNECT`，随后协调接收线程退出、连接状态更新和描述符释放；重连前确保旧线程已退出。服务端收到 `DISCONNECT`、读到流结束或发生不可恢复的错误时，从在线列表移除连接并释放资源。明确由哪个线程关闭描述符，防止重复关闭或继续使用已失效的连接。

客户端可采用以下退出顺序：先停止接收新命令，正常连接时完整发送 `DISCONNECT`，再设置退出标志并调用 `shutdown`，使接收线程结束等待；由管理连接的线程调用 `join`，确认接收线程已退出后，统一 `close` 并重置状态。接收线程发现对端关闭或出错时，也要通知连接管理逻辑完成同样的清理。连接状态、客户端 ID 和描述符等共享数据需同步访问；等待线程退出时不要持有它退出所需的互斥锁。服务端工作线程同样需要明确采用 `join` 或 `detach` 管理生命周期。

!!! note "说明"

    - 请将服务端的监听端口设置为你的学号后四位。
    - 由于多个线程会同时读写 `clients` 这个共享容器，需要用互斥锁保护添加、查询和删除，避免数据竞争和程序崩溃。不要在持有在线列表的锁时执行可能阻塞的收发操作。

查询响应和转发消息可能由不同线程发给同一个客户端。需要协调对同一套接字的发送，确保一条完整消息的字节不会和另一条交错，并避免该连接关闭后还有线程继续使用它。

### 3.3 编译程序

监听端口按十进制填写。学号后四位对应的端口若小于 1024 或已被占用，可改用一个未占用的非特权端口，客户端填写服务端实际使用的端口。完成实现后，在 `zju-comnet-labs-2026` 根目录执行：

```bash
g++ -pthread client/client.cpp client/func.cpp -o client/client.out
g++ -pthread server/server.cpp -o server/server.out
```

### 3.4 测试环节

按下面的步骤验证本组程序，并记录实际结果。终端日志仅作参考，菜单文字、客户端 ID 和输出顺序可以因实现而异。截图和分析要求见实验报告模板。

#### 3.4.1 启动程序与建立连接

1. 在第一个终端运行 `./server/server.out`，确认服务端已监听。
2. 在同一台虚拟机另开两个终端，从仓库根目录分别运行 `./client/client.out`。
3. 两个客户端分别输入 `connect`，填入 `127.0.0.1` 和服务端端口。等待各自显示客户端 ID。

两个客户端应显示不同的 ID。同机测试时，它们的 IPv4 地址相同，源端口不同。如果连接失败，先检查服务端进程、监听地址和端口是否与客户端输入一致。

**服务端启动示例**

```text
[SRV] Server Building
[SRV] Server Build Successfully.
[SRV] Waiting for packs.
```

**客户端启动示例**

```text
[SYS] Nice to meet you, dear client! (^_~)
[SYS] Welcome to use my communication service.
[SYS] Please choose one from the following services:

[HELP]
connect  Try to connect to the server.
time     Get the server time.
name     Get the server host name.
list     List connected clients.
message  Send a message to another client.
disconnect  Disconnect from the server.
exit     Exit from this communication.

[CLI] Your command:
```

**建立连接示例**

```text
// client
[CLI] Your command: connect

[CONNECT]
[SYS] Please enter the IP address and port you want to connect to.
[CLI] IP address: 127.0.0.1
[CLI] Port number: <服务端实际监听端口>
[SYS] Connecting ...
[SYS] Connection Success!

[CLI] Your command:
[SYS] Your Client ID is 4

// server
[SRV] Client 4 connect successfully!
[SRV] Client ID returned.
```

#### 3.4.2 查询、消息转发与断开

**查询时间、主机名和在线列表**

两个客户端连接后，分别执行 `time`、`name` 和 `list`。时间和主机名来自服务端，列表显示两个在线客户端各自的 ID、IPv4 地址和源端口。以下是查询时间时的输出示例：

```text
// client
[CLI] Your command: time

[TIME]
[SYS] Request Sending Success

[CLI] Your command:
[SYS] Current Time is: ...

// server
[SRV] Receive a TIME request from client 4
[SRV] Time Sending Back Successfully.
```

**验证消息转发**

A 向 B 发送消息，然后交换角色。接收端显示正确的发送者 ID 和原始内容；发送端收到转发结果。向不存在的 ID 发送时，发送端收到错误提示。客户端显示转发成功前，应先收到服务端的成功响应。以下示例中，客户端 5 向客户端 4 发送消息：

```text
// client 5
[CLI] Your command: message

[MESSAGE]
[SYS] Please Enter Other Clients' ID and the Message (only one line)
[CLI] Client ID: 4
[CLI] Message: hello, this is client 5.
[SYS] Message Sending Success.

// server
[SRV] Receive a MESSAGE request from client 5
[SRV] Message Sending Success

// client 4
[RECEIVE MESSAGE]
[SYS] Client 5 Just Sent A Message to you:
hello, this is client 5.
```

**验证断开、重连与退出**

A 执行 `disconnect`，待服务端结束该连接后，B 再查列表，确认原连接已移除。A 重连后可以正常查询和收发，然后执行 `exit`；B 应仍能使用服务。接着重新启动并连接 A，直接结束 A 的进程，检查服务端是否清理该连接，以及 B 是否仍能正常查询和收发。执行 `exit` 时，如果客户端仍处于连接状态，应先断开再退出。以下为主动断开的示例：

```text
// client
[CLI] Your command: disconnect

[DISCONNECT]
[SYS] Disconnection Success

// server
[SRV] Client 4 requested disconnect.
[SRV] Client 4 Disconnect Successfully.
```

直接结束客户端进程与客户端断网是两个不同场景。断网时，远端服务端未必立即发现连接失效，不能把服务端没有马上移除连接直接判定为错误。相关检测方式和分析要求见实验报告模板。

#### 3.4.3 消息边界与并发测试

保留服务端运行，重新启动已退出的客户端并完成连接，再进行连续请求和并发测试。

| 测试项目 | 操作与通过条件 |
| --- | --- |
| 消息边界 | 用两条相邻的测试消息检查接收逻辑：将其中一条拆成多次输入给解析器，再将两条完整消息合在一次输入中。两种情况下都应正确解析消息，且不会把不完整的消息提前交给业务处理。 |
| 连续请求 | 让一个已注册客户端在一次操作中连续发出 100 条 `TIME` 请求，无需等前一条回复再发下一条；确认成功发送请求数、服务端处理请求数和客户端收到的完整有效 `TIME` 响应数均为 100。 |
| 并发请求 | 两个已注册客户端并行执行上一步，各发出 100 条请求。按客户端分别统计发送、服务端处理和有效响应数，三者均应为 100；可在并发期间再发送一条转发消息，检查转发通知和查询响应能否正确区分。 |

可给客户端添加临时的批量发送入口，并在服务端按客户端记录处理请求的次数。每轮测试应先确认上一轮请求已处理完毕，再清零计数，只执行本轮批量请求。完整发送一条请求后才计入成功发送数；接收方按**解析完成且类型正确的应用层消息**计数，`SIGNAL` 和错误响应应单独统计。

设置并记录明确的测试等待期限，例如从批量请求发送完成起等待 10 秒。达到期限后仍未收到全部响应，或计数超过预期，都应记录为未通过，不要无限等待或忽略多余响应。`recv` 调用次数和 TCP 报文段数不能作为响应条数。若测试未通过，记录现象后检查消息边界、发送返回值和连接状态，再重新测试。

