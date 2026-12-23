# Lab 5 综合实验：完整的 TCP 实现

!!! warning "注意"
    实验报告提交截止时间为 2026 年 12 月 13 日 23:59。

    提交作业时请同时提交实验报告和源代码（可以只提交已修改的部分）。

!!! note "2026.12.1更新"
    最终双端模拟终端测试常见问题。


## 1 引言

在上一次实验中，我们实现了 TCPReceiver 和 TCPSender。本次实验将由 TCPConnection 协调这两个模块，管理双向字节流、确认信息、连接建立和关闭，并通过 TCP/IP 协议栈完成端到端通信。具体而言，我们将：

- 组合 TCPReceiver 和 TCPSender，同时接收和发送数据。
- 实现 TCPConnection 的连接建立、半关闭、正常关闭与异常终止。
- 将 TCP 与此前实现的网络接口、IP 路由整合，验证端到端通信。

![TCPConnection、TCPSender、TCPReceiver 与字节流结构图](assets/lab4/total.png){ style="display:block; margin:0 auto; width:80%; height:auto;" }

开始实验前，确认此前实现的 ByteStream、StreamReassembler、TCPReceiver、TCPSender、NetworkInterface 和 Router 均通过相应测试。

## 2 三次握手与四次挥手

TCP 是面向连接的传输层协议。一条连接通常经历**连接建立、数据传输和连接释放**三个阶段。建立连接时双方交换并确认初始序列号，通常称为“三次握手”；关闭时双方分别结束各自的发送方向，常见的四报文交互过程称为“四次挥手”。

![TCP 连接建立、数据传输和连接释放的常见过程](assets/lab5/connection.png){ style="display:block; margin:0 auto; width:60%; height:auto;" }

### 2.1 三次握手

以客户端主动连接、服务器端被动监听为例：

1. 客户端发送 SYN，序列号为 x，由 CLOSED 进入 SYN-SENT。
2. 服务器端在 LISTEN 状态收到 SYN，发送 SYN+ACK，序列号为 y、确认号为 x+1，并进入 SYN-RECEIVED。
3. 客户端收到 SYN+ACK 后发送 ACK，确认号为 y+1，并进入 ESTABLISHED；服务器端收到有效确认后也进入 ESTABLISHED。

![SYN、SYN+ACK 和 ACK 的三次握手交互](assets/lab5/connestab.png){ style="display:block; margin:0 auto; width:80%; height:auto;" }

!!! note "确认号与握手重传"
    ACK 是标志位，表示确认号字段有效；确认号是一个序列号值，表示接收方下一个期望的位置。SYN 占用一个序列号空间，因此确认 SYN 时需要加 1。

    第三次握手使服务器端确认客户端已收到服务器的初始序列号，也可以同时携带数据。如果纯 ACK 丢失，后续携带有效确认号的数据段也可能完成服务器端的握手；或者服务器端重传 SYN+ACK，由客户端再次确认。关键是确认号和连接状态满足处理条件，不能只凭 ACK 标志置 1 判断握手完成。

### 2.2 四次挥手

以下以一端先主动关闭、另一端稍后关闭为例。主动关闭方可以是客户端，也可以是服务器端：

1. 主动关闭方在先前提交的数据发出后发送 FIN，进入 FIN-WAIT-1。FIN 标记本方向字节流结束。
2. 对端发送 ACK 并进入 CLOSE-WAIT；主动关闭方收到对本端 FIN 的确认后进入 FIN-WAIT-2。此时主动关闭方仍可接收，对端仍可继续发送数据。
3. 对端完成发送后发送 FIN，进入 LAST-ACK。
4. 主动关闭方确认对端 FIN 并进入 TIME-WAIT；对端收到确认后进入 CLOSED。主动关闭方等待 2×MSL 后关闭。

ACK 与 FIN 可以合并发送，也可能出现同时关闭。因此，“四次挥手”描述常见情形，并非每条连接都严格交换四个独立报文。

![主动关闭、半关闭和双方结束字节流的常见交互](assets/lab5/connclose.png){ style="display:block; margin:0 auto; width:80%; height:auto;" }

!!! note "TIME-WAIT 与实验中的 linger"
    MSL 是 Maximum Segment Lifetime（报文段最大生存时间），表示旧报文段在网络中可能存在的最长时间。TIME-WAIT 为最终 ACK 丢失后响应重传 FIN、以及旧报文段退出网络留出时间。

    本实验使用 `10 * _cfg.rt_timeout` 作为简化的 linger 时长，单位为毫秒，不要求估算实际网络的 MSL。`_cfg.rt_timeout` 是初始重传超时配置，不是 Sender 指数退避后的当前 RTO。具体关闭条件见第 3.1 节的“决定何时结束”。

### 2.3 RST 标志

RST 表示连接复位。它可用于拒绝不存在的连接或中止已有连接；是否发送、如何接收处理，取决于 TCP 状态和报文有效性，不能笼统理解为“出现异常就自动发送 RST”。

本实验要求：收到带 RST 标志的段后，将入站和出站字节流标记为错误并终止连接；本端因连续重传次数超过上限而放弃连接时，发送 RST 并终止。连接尚未正常关闭就析构时，也需要处理异常终止。

![TCP 首部中的 RST、SYN、FIN 和 ACK 等字段](assets/lab4/tcpheader.png){ style="display:block; margin:0 auto; width:80%; height:auto;" }

RST 可以同时携带 ACK 标志，具体标志取决于场景；它与 FIN 的正常关闭流程不同。本实验收到 RST 后不再走 FIN 握手，也不应产生 ACK/RST 循环应答。

## 3 你的任务

### 3.1 代码实现

本次实验需要结合之前实现的 TCPReceiver 和 TCPSender，实现能够同时收发数据、管理连接状态的 TCPConnection。连接的主要状态切换可以看成一个有限状态机，如图所示。

![TCP 连接状态转换示意](assets/lab5/dfs.png){ style="display:block; margin:0 auto; width:80%; height:auto;" }

具体而言，你需要实现 `libsponge/tcp_connection.cc` 和 `libsponge/tcp_connection.hh` 中的函数，主要有以下四个部分：

1. 接收部分

    ```cpp
    void TCPConnection::segment_received(const TCPSegment &seg);
    // 1. 如果连接已经终止，则不再处理新段；否则更新距最近一次接收段的计时。
    // 2. 如果设置了 RST 标志，将入站流和出站流都设置为错误状态，并终止连接。
    // 3. 将其他报文段交给 TCPReceiver，处理 seqno、SYN、payload 和 FIN。
    // 4. 如果设置了 ACK 标志，将 ackno 和窗口大小交给 TCPSender，并尝试填充发送窗口。
    // 5. 本端已有 ackno 时，对占用序列号空间的段发送 ACK。可以将确认信息
    //    搭载在待发送数据段中；没有其他段可发时，再生成空 ACK。
    // 6. 对 keep-alive 空探测段回复当前 ACK：本端 ackno 已存在、
    //    length_in_sequence_space() == 0，且 seg.header().seqno == ackno - 1。
    //    序列号比较使用 WrappingInt32 的循环语义。
    //
    // 注意：
    // - Keep-alive 不等同于所有序列号不可接受的段。
    // - 不要无条件对普通纯 ACK 再发 ACK，也不要对收到的 RST 循环应答。
    // - 被动建立连接时，需要协调 Sender 发出 SYN，再补充 Receiver 的 ACK，
    //   形成 SYN+ACK。
    ```

2. 发送部分

    ```cpp
    // TCPConnection 通过以下过程发送 TCPSegment：
    // 1. TCPSender 生成报文段，设置 seqno、SYN、FIN 和 payload，并加入待发送队列。
    // 2. TCPConnection 取出待发送段；如果 TCPReceiver 已有 ackno，则写入该确认号
    //    并设置 ACK 标志。尚无 ackno 时，不应伪造有效 ACK。
    // 3. 写入当前接收窗口，窗口值不得超过 TCP 首部 win 字段的 16 位上限。
    // 4. 将补充后的段放入 TCPConnection 的 segments_out() 队列，供调用方发送。
    //
    // connect()、write()、end_input_stream()、接收报文和计时等事件都可能触发发送。
    // 可以将公共的队列转移和首部补充过程封装为辅助方法。
    ```

3. 时间检测

    ```cpp
    void TCPConnection::tick(const size_t ms_since_last_tick);
    // 调用方通过 ms_since_last_tick 推进时间，不需要在实现中读取系统时钟。
    // TCPConnection 需要：
    // 1. 推进本端接收计时，并将时间增量交给 TCPSender。
    // 2. 如果 _sender.consecutive_retransmissions() > TCPConfig::MAX_RETX_ATTEMPTS，
    //    将两条流标记为错误，发送 RST 段并终止连接。
    // 3. 转移 Sender 因超时产生的待发送段，并检查连接是否满足正常关闭条件。
    ```

4. 决定何时结束

    - **异常终止**：收到 RST 时，将两条字节流设为错误，并将 `_is_active` 设为 `false`。本端因连续重传次数超过上限，或连接未正常结束就析构时，也需要发送 RST 并终止连接。收到 RST 时无需再发送 RST；异常终止可能导致未确认或仍在途的数据丢失。

    - **正常关闭**：需要同时满足以下三个条件：
        1. 入站流已按序接收全部数据和 FIN，即 `inbound_stream().input_ended()` 为真；不要求应用已读空接收缓冲区。
        2. 出站字节流已到达 EOF，且 FIN 已发送。
        3. 本端发送的全部序列号空间（包括 FIN）已被确认，没有未确认数据。

    - 满足上述条件后，还需要根据 `_linger_after_streams_finish` 判断是否等待：
        - 该变量初始为 `true`。若入站流先结束，而 Sender 尚未结束出站流，则将其设为 `false`。
        - 为 `false` 时，可以立即关闭连接。
        - 为 `true` 时，需要满足 `time_since_last_segment_received() >= 10 * _cfg.rt_timeout` 才能关闭。
        - 每次收到新的入站段都要更新接收计时。在 linger 期间收到重传 FIN 时，应再次回复 ACK，并重新计算等待时间。

此外，还需要实现头文件中声明的 `connect()`、`write()`、`end_input_stream()`、`active()`、相关访问器和析构处理。`write()` 返回实际写入的字节数；`end_input_stream()` 只结束出站流，仍允许继续读取入站数据。

### 3.2 测试环节

#### 3.2.1 实验代码测试

完成代码并重新编译后，在 `/home/cs144/zju-comnet-labs-2026/build` 目录下运行 `make check` 进行测试。该目标会检查 TUN/TAP 设备，首次配置时按终端提示输入 sudo 密码。若实现正确，输出应类似如下内容（测试编号、数量和耗时可能不同）：

```text
Test project /home/cs144/zju-comnet-labs-2026/build
        Start   1: t_wrapping_ints_cmp
  1/164 Test   #1: t_wrapping_ints_cmp ..............   Passed    0.00 sec

...

163/164 Test #168: t_isnD_128K_8K_L .................   Passed    0.28 sec
        Start 169: t_isnD_128K_8K_lL
164/164 Test #169: t_isnD_128K_8K_lL ................   Passed    0.67 sec

100% tests passed, 0 tests failed out of 164

Total Test time (real) =  46.21 sec
[100%] Built target check
```

#### 3.2.2 Webget 模块替换测试

在 Lab2 中，我们使用现成的 `TCPSocket` 实现了一个简易的 Webget。本次实验需要将其替换为自己实现的 TCP 协议栈，并重新测试。具体而言，修改 `apps/webget.cc`：

- 将 `#include "socket.hh"` 替换为 `#include "tcp_sponge_socket.hh"`。
- 将代码中的 `TCPSocket` 替换为 `FullStackSocket`。
- 在 `get_URL()` 中读完 HTTP 响应、确认到达 EOF 后，调用 `socket.wait_until_closed();`。其中 `socket` 使用实际的 socket 变量名。

完成后重新编译，在 `build/` 目录下运行 `make check_webget` 进行测试。`FullStackSocket` 使用 `tap10`，需先完成上一节的 TUN/TAP 配置，并确保虚拟机可以访问测试服务器。若实现正确，输出应类似如下内容：

```text
Test project /home/cs144/zju-comnet-labs-2026/build
    Start 31: t_webget
1/1 Test #31: t_webget .........................   Passed    1.07 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   1.07 sec
[100%] Built target check_webget
```

#### 3.2.3 最终模拟终端测试

本节在同一虚拟机中使用本地 UDP 中继连接两端。使用课程仓库更新后的 `apps/bouncer.cc`，其固定绑定回环地址 `127.0.0.1` 的 UDP 3000、3001 两个端口。修改源码后，先在 `build/` 目录重新编译：

```bash
cmake --build . --target bouncer lab4
```

打开三个终端，均进入 `build/` 目录，依次启动中继、服务器端和客户端。

```bash
# 终端 1，先启动本地中继
./apps/bouncer

# 终端 2，启动服务器端
./apps/lab4 server 127.0.0.1 3000

# 终端 3，启动客户端
./apps/lab4 client 127.0.0.1 3001
```

中继启动后应显示 `Local relay ready: UDP 127.0.0.1:3000 <-> 127.0.0.1:3001`。这里的 3000、3001 是中继使用的一对 UDP 端口。两端程序启动时会发送空 UDP 数据报登记源地址，中继再将收到的非空载荷原样转发给另一端。本地测试无需访问外部中继，也无需修改虚拟机的 NAT 或桥接配置。

成功连接后，可以在任意一端输入文本并按回车发送，观察对端是否收到。测试数据至少包括你的**学号和姓名**。最后在两端分别按 `Ctrl+D` 结束输入，并等待双方正常退出。一端结束输入后，另一端仍可继续发送；不要用 `Ctrl+C` 代替正常关闭测试。

双方退出后，在中继终端按 `Ctrl+C` 停止 `bouncer`。将连接建立、双向数据传输和双方正常关闭后的终端截图放入实验报告。

下图为尚未按 `Ctrl+D` 结束输入时的模拟传输示例：

![双端模拟传输的过程示例](assets/lab5/example.png)

!!! note "双端测试常见问题"
    本节可使用以下两种本地 UDP 转发方案。

    1. **使用课程仓库的 `bouncer` 工具**。按上述三终端流程运行。旧版 `bouncer` 会尝试绑定大量端口；如果仍出现该现象，检查 `apps/bouncer.cc` 是否已更新为只创建一对端口，并重新编译、停止旧进程后再启动。该固定端口版本不读取命令行端口参数。若 3000 或 3001 被占用，可改用另一对空闲端口，同时修改源码中端口循环的起止值、启动提示和两端命令，再重新编译。

    2. **编写本地 Python 转发脚本**。也可通过 Python 编写一个 UDP 转发脚本，在 `127.0.0.1` 上绑定两个端口。收到数据报时先记录该端的源地址，包括空数据报；对端地址已知后，将收到的非空载荷通过对端对应的套接字原样转发。两端程序分别连接脚本绑定的两个端口。

    若连接超时，先检查中继进程是否运行、两端是否使用同一对中继地址与端口，以及中继是否已登记双方源地址，再结合日志检查实验代码的 ARP、路由和 TCP 实现。不要仅凭超时就判定 TCP 实现或网络环境存在问题。
