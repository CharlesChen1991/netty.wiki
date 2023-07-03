# Java IO
![image](https://github.com/CharlesChen1991/netty/assets/25970916/29db6a20-6980-479a-9b0f-0b8a377f4b08)
本文会结合Netty来对java IO 相关知识进行较为完整的讲解,整个介绍脉络为：
* Java IO
> * 概述
> * 从传输方式的划分：Stream/Reader
> * 从数据格式的划分：file/array/pipe/data/buffer/print/object/transfer
> * Java IO的代码理解-装饰者模式
> * 网络IO概况
> * UNIX IO 模型介绍
>> * 阻塞IO
>> * 非阻塞IO
>> * IO复用
>> * 信号驱动IO
>> * 异步IO
* Java NIO 
> * 概述 - 流与块
> * 通道（Channel）
> * 缓冲区（Buffer）
> * 选择器（Selector）
> * NIO带来的问题
>> * 惊群  

***
### Java IO - 概述
**IO：** 指Input/Output，即输入和输出。其以内存为中心。
**Input：** 指从外部读入数据到内存，例如，把文件从磁盘读取到内存，从网络读取数据到内存等等。  
**Output：** 指把数据从内存输出到外部，例如，把数据从内存写入到文件，把数据从内存输出到网络等等。  
**同步IO：** 指读写IO时代码必须等待数据返回后才继续执行后续代码，它的优点是代码编写简单，缺点是CPU执行效率低。   
**异步IO：** 指读写IO时仅发出请求，然后立刻执行后续代码，它的优点是CPU执行效率高，缺点是代码编写复杂。 

### Java IO - 传输方式
IO可以从传输方式上分为**_字节流_**和**_字符流_**两类；其中，字节流读取单个字节，字符流读取单个字符(一个字符根据编码的不同，对应的字节也不同，如 UTF-8 编码中文汉字是 3 个字节，GBK编码中文汉字是 2 个字节。)字节流用来处理二进制文件(图片、MP3、视频文件)，字符流用来处理加工文本文件(可以看做是特殊的二进制文件，使用了某种编码，人可以阅读)。  
对于处理字节流，可以直接基于Stream来操作，而假若需要处理字符流，则需要用到Reader/Writer。  

	public class CommonIOExample {
        public void testCommonFileRead() throws IOException {
            String filePath = this.getClass().getClassLoader().getResource("charfile.txt").getPath();

            // File -> InputStream | Reader -> Memory
            InputStream inputStream = new FileInputStream(filePath);
            byte[] inputBuffer = new byte[10];
            while (inputStream.read(inputBuffer) > 0) {
                System.out.println(new String(inputBuffer));
            }
            inputStream.close();
            //Begin use reader
            System.out.println("---------------------------------");
            FileReader reader = new FileReader(filePath);
            char[] buffer = new char[10];
            if (reader.ready()) {
                while (reader.read(buffer) > 0) {
                    for(int i = 0 ; i < 10 ; i++)
                        System.out.print(buffer[i]);
                    System.out.println("");
                }
            }
            reader.close();
        }
        public static void main(String[] args) throws IOException {
            new CommonIOExample().testCommonFileRead();
        }
	}

其中文件内容为： "This is a demo for normal io operation" ; 输出如下：  
<img width="310" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/676f6c35-7c53-45a5-b06e-ff4eec764294">  


    ### 这里大家发现问题了吗？   
    	可以看到，在最后一次循环中，结尾字符多了一个o;是因为我们在读取数组时，没进行重新初始化（当然，也可以按读取到的字符/字节数来打印，也可以得到理想结果）


这里可以看到，当我们直接用InputStream去接收字节流，用reader则是可以自动转换成字符流；假如文件中包含中文的话又会如何呢？  
我们将文件内容改成 “This is a demo for normal io operation 同时我们试试中文”，接下来看看输出：  
<img width="287" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/15cc5191-1bbc-4a1a-bcd0-b8e76a0f7f11">  
可以明显看到，Stream 加载数据到内存时，并没有按可读的方式来拆分读取（读取位数不一样），导致出现乱码，接下来我们改一下程序，将读进来的最后一轮的数据从新追加写回文件  
        

        package javaio;

        import java.io.*;

        /**
         * Created by charles on 2023/6/4.
         */
        public class CommonIOExample {


            public void testCommonFileRead() throws IOException {
                String filePath = this.getClass().getClassLoader().getResource("charfile.txt").getPath();

                // File -> InputStream | Reader -> Memory
                InputStream inputStream = new FileInputStream(filePath);
                byte[] inputBuffer = new byte[10];
                while (inputStream.read(inputBuffer) > 0) {
                    System.out.println(new String(inputBuffer));
                }
                inputStream.close();
                //Begin use reader
                System.out.println("---------------------------------");
                FileReader reader = new FileReader(filePath);
                char[] buffer = new char[10];
                if (reader.ready()) {
                    while (reader.read(buffer) > 0) {
                        for(int i = 0 ; i < 10 ; i++)
                            System.out.print(buffer[i]);
                        System.out.println("");
                    }
                }
                reader.close();

                FileWriter fwriter = new FileWriter(filePath,true);
                fwriter.write(buffer);
                fwriter.close();

                FileOutputStream fileOutputStream = new FileOutputStream(filePath,true);
                fileOutputStream.write(inputBuffer);
                fileOutputStream.close();

            }
            public static void main(String[] args) throws IOException {
                new CommonIOExample().testCommonFileRead();
            }
        }

最终输出文件内容为：  
<img width="731" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/b4e7480b-4ff8-4833-bfab-0425caa0980a">  
可以理解为，无论是用那种方式去读取，只要我们不修改其内容，信息均不会被破坏。

***
### JavaIO - 从数据格式的划分
其实不同的数据格式Java基本上也提供了不同的操作对象；我们以java8为例，从读取上的类关系图可以理解各种可读数据格式
<img width="1569" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/667253ea-e403-4679-9afa-498294903e2d">  
同样的，写操作上：  
<img width="1558" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/0279b4e6-170e-4734-89d3-604df30dd9c0">  
其实我们可以理解为 _**Reader/Writer 实质是在 Stream基础上提供了包装的序列化方式**_  

***
### JavaIO的设计模式-装饰者模式
上面讲了Java的类图结构，可以清晰看到类之间的关系。使用装饰者模式主要意图为动态地给一个对象添加一些额外的职责。就增加功能来说，装饰器模式相比生成子类更为灵活。
而装饰者模式代码关键有两点： 1、Component 类充当抽象角色，不应该具体实现。 2、修饰类引用和继承 Component 类，具体扩展类重写父类方法。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/b804c9e5-9c60-49b8-b954-6616f5ac1633)  
以 InputStream 为例，InputStream 是抽象组件；FileInputStream 是 InputStream 的子类，属于具体组件，提供了字节流的输入操作；FilterInputStream 属于抽象装饰者，装饰者用于装饰组件，为组件提供额外的功能。例如 BufferedInputStream 为 FileInputStream 提供缓存的功能。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/92cde27e-cba7-4166-bccb-eb0262d877b8)  
实例化一个具有缓存功能的字节流对象时，只需要在 FileInputStream 对象上再套一层 BufferedInputStream 对象即可。  
        FileInputStream fileInputStream = new FileInputStream(filePath);  
        BufferedInputStream bufferedInputStream = new BufferedInputStream(fileInputStream);  

***

### JavaIO - 网络IO概况
其实Steam类里面还有一个特别的类，SocketInputStream，其继承了FileInputStream, 他和文件息息相关，也是网络IO中的关键一环。我们先看看常规的网络模型以及SOCKET（套接字）的位置：  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/21f76ce9-d9a6-466b-bbff-ec504b56d598)  
以下是一个典型的应用服务器上的连接情况。客户的各种设备通过Http协议与Tomcat进程交互，Tomcat需要访问Redis服务器，它与Redis服务器也建了好几个连接。虽然客户端与Tomcat建的是短连接，很快就会断开，Tomcat与Redis是长连接，但是它们本质上都是一样的。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/8195ac2c-b836-4955-bb01-f3104862e6f5)  
建立一个Socket后，就是"本地IP+port与远端IP+port"的一个配对，这个Socket由应用进程调用操作系统的系统调用创建，在内核空间会有一个与之对应的结构体，而应用程序拿到的是一个文件描述符(File Describer)，就跟打开一个普通的文件一样，可以读写。不同的进程有自己的文件描述符空间，比如进程1中有个socket的fd为100，进程2中也有一个socket的fd为100，它们对应的socket是不一样的（当然也有可能一样，因为socket也可以共享)。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/6c038ea1-710a-412b-8a7c-a29cf1556ce3)  
Socket是全双工的，可以同时读和写。  
对于不同的应用场景，选用的网络IO模型以及其它方面的选项都不一样。  
例如针对客户端的http 请求，我们一般使用短连接，因为客户太多，同时使用App的客户可能很多，但是同一时刻发送请求的客户端远少于正在使用的客户数，如果都建立长连接，内存肯定不够用，所以会用短连接，当然会有http的keep-alive策略，让一次tcp连接多交互几次http数据，这样能减少建链。而对于系统内部的应用，例如Tomcat访问Redis，访问的机器数有限，如果每次都用短连接，会有太多的损耗用在建链上，所以用长连接，可以大大提高效率。  
以上说的是长连接和短连接，一般在讨论IO模型时不考虑这个，而是考虑的同步异步，阻塞非阻塞等。而要确定哪种IO模型，也得看场景，对于CPU密集型的应用，例如一次请求需要两个核不停的100％跑1分钟，然后返回结果，这种应用使用哪种IO模型都差不多，因为瓶颈在CPU。所以一般是IO密集型的的应用才考虑如何调整IO模型以获取最大的效率，最典型的就是Web应用，还有像Redis这种应用。  

***

### UNIX IO 模型介绍
**阻塞IO：**  
在应用调用recvfrom读取数据时，其系统调用直到数据包到达且被复制到应用缓冲区中或者发送错误时才返回，在此期间一直会等待，进程从调用到返回这段时间内都是被阻塞的称为阻塞IO；  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/cfd1deab-e702-4645-b905-c65e10e3ced6)  
**非阻塞IO:**    
非阻塞IO是在应用调用recvfrom读取数据时，如果该缓冲区没有数据的话，就会直接返回一个EWOULDBLOCK错误，不会让应用一直等待中。在没有数据的时候会即刻返回错误标识，那也意味着如果应用要读取数据就需要不断的调用recvfrom请求，直到读取到它数据要的数据为止。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/7aa6ae88-3250-4ed8-9198-746f4fb8f300)  
**IO复用:**  
试想，并发情况下服务器很可能一瞬间会收到成千上万的请求，假如以非阻塞IO去处理，则需要相应创建成千上万的线程去不断轮训，浪费大量的资源。故产生了IO复用模型。进程通过将一个或多个fd传递给select，阻塞在select操作上，select帮我们侦测多个fd是否准备就绪，当有fd准备就绪时，select返回数据可读状态，应用程序再调用recvfrom读取数据。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/32e650c8-6fc5-4d42-afb2-058822646ec7)  
**信号驱动IO:**  
在IO复用模型中，select 是以循环的方式去进行，过于暴力且有可能大部分请求均为无效请求。于是便衍生出信号驱动IO模型，首先开启套接口信号驱动IO功能，并通过系统调用sigaction执行一个信号处理函数，此时请求即刻返回，当数据准备就绪时，就生成对应进程的SIGIO信号，通过信号回调通知应用线程调用recvfrom来读取数据。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/c97cfaba-359e-443c-91fc-4450339bc908)  
**异步IO:**  
应用告知内核启动某个操作，并让内核在整个操作完成之后，通知应用，这种模型与信号驱动模型的主要区别在于，信号驱动IO只是由内核通知我们合适可以开始下一个IO操作，而异步IO模型是由内核通知我们操作什么时候完成。  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/c362dd06-2f2d-4fb9-b522-7e4205a9e4fe)  
以下为各个IO场景的整体对比：  
![image](https://github.com/CharlesChen1991/netty/assets/25970916/99fb3c68-40a1-4f00-91f2-a3ab3356154c)  
最后总结几个重要概念：  
_**阻塞IO**_ 和 _**非阻塞IO**_： 这两个概念是程序级别的。主要描述的是程序请求操作系统IO操作后，如果IO资源没有准备好，那么程序该如何处理的问题: 前者等待；后者继续执行(并且使用线程一直轮询，直到有IO资源准备好了)  
**_同步IO_** 和 _**非同步IO**_：这两个概念是操作系统级别的。主要描述的是操作系统在收到程序请求IO操作后，如果IO资源没有准备好，该如何响应程序的问题: 前者不响应，直到IO资源准备好以后；后者返回一个标记(好让程序和自己知道以后的数据往哪里通知)，当IO资源准备好以后，再用事件机制返回给程序。  
以下展示一个很常见的Java Socket BIO的实现：  
_**服务器端：**_  
> 	    public class DemoServer {
> 	    public static void main(String[] args) {
> 	        try {
> 	            ServerSocket serverSocket = new ServerSocket(ConcurrentSender.port);
> 	            while (true) {
> 	                Socket requestSocket = serverSocket.accept();
> 	                handleSocket(requestSocket);
> 	            }
> 	        } catch (IOException e) {
> 	            e.printStackTrace();
> 	        }
> 	    }
> 	    private static void handleSocket(Socket requestSocket) throws IOException {
> 	        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:SS");
> 	        InputStream in = requestSocket.getInputStream();
> 	        OutputStream out = requestSocket.getOutputStream();
> 	        byte[] request = new byte[1024];
> 	        int inResp = in.read(request); // 这里一定不能while 循环去读， 不然 read 方法依然是阻塞的
> 	        System.out.println(String.format("[%s][%s]接收到来自端口%s 的通讯消息:%s", sdf.format(new Date()), inResp, requestSocket.getPort(), new String(request)));
> 	        out.write("回发响应信息！".getBytes());
> 	        in.close();
> 	        out.close();
> 	        requestSocket.close();
> 	    }
> 	    }
  
_**客户端**_  

>	 public class ConcurrentSender implements Runnable {	
>
>	    public static void main(String[] args) throws InterruptedException {
>	        Integer concurrentCount = 30;
>	        CountDownLatch countDownLatch = new CountDownLatch(concurrentCount);
>	        for (int i = 0; i < concurrentCount; i++, countDownLatch.countDown()) {
>	            new Thread(new ConcurrentSender(i, countDownLatch)).start();
>	        }
>	        synchronized (ConcurrentSender.class) {
>	            ConcurrentSender.class.wait();
>	        }
>	    }	
>
>	    public static final int port = 10000;	
>
>	    private Integer id;	
>
>	    private CountDownLatch watcher;	
>
>	    public ConcurrentSender(Integer id, CountDownLatch countDownLatch) {
>	        this.id = id;
>	        this.watcher = countDownLatch;
>	    }	
>
>	    @Override
>	    public void run() {
>	        InputStream in = null;
>	        OutputStream out = null;
>	        Socket socket = null;
>	        try {
>	            socket = new Socket("127.0.0.1", port);
>	            in = socket.getInputStream();
>	            out = socket.getOutputStream();
>	            watcher.await();
>	            out.write(String.format("Client [%s] 正在给你发送消息 ", id).getBytes());
>	            out.flush();
>	            System.out.println(String.format("Client [%s] 发送消息完成 ", id));
>	            byte[] resp = new byte[1024];
>	            while (in.read(resp) > 0) {
>	                System.out.println(String.format("Client [%s] got response : %s", id.toString(), new String(resp)));
>	            }	
>
>	        } catch (InterruptedException e) {
>	            e.printStackTrace();
>	        } catch (UnknownHostException e) {
>	            e.printStackTrace();
>	        } catch (IOException e) {
>	            e.printStackTrace();
>	        } finally {
>	            try {
>	                if (in != null) {
>	                    in.close();
>	                }
>	                if (out != null) {
>	                    out.close();
>	                }
>	                if (socket != null && !socket.isClosed()) {
>	                    socket.close();
>	                }
>	            } catch (IOException e) {
>	                e.printStackTrace();
>	            }
>	        }
>	    }
>	 }
  
## Java NIO 
### 概述  
I/O 与 NIO 最重要的区别是数据打包和传输的方式，I/O 以流的方式处理数据，而 NIO 以块的方式处理数据。  
面向流的 I/O 一次处理一个字节数据: 一个输入流产生一个字节数据，一个输出流消费一个字节数据。为流式数据创建过滤器非常容易，链接几个过滤器，以便每个过滤器只负责复杂处理机制的一部分。不利的一面是，面向流的 I/O 通常相当慢。  
面向块的 I/O 一次处理一个数据块，按块处理数据比按流处理数据要快得多。但是面向块的 I/O 缺少一些面向流的 I/O 所具有的优雅性和简单性。  
I/O 包和 NIO 已经很好地集成了，java.io.* 已经以 NIO 为基础重新实现了，所以现在它可以利用 NIO 的一些特性。例如，java.io.* 包中的一些类包含以块的形式读写数据的方法，这使得即使在面向流的系统中，处理速度也会更快。  
### 通道与缓冲区
**通道 Channel** 是对原 I/O 包中的流的模拟，可以通过它读取和写入数据。通道与流的不同之处在于，流只能在一个方向上移动(一个流必须是 InputStream 或者 OutputStream 的子类)，而通道是双向的，可以用于读、写或者同时用于读写。  
通道包括以下类型:  
FileChannel: 从文件中读写数据；  
DatagramChannel: 通过 UDP 读写网络中数据；  
SocketChannel: 通过 TCP 读写网络中数据；  
ServerSocketChannel: 可以监听新进来的 TCP 连接，对每一个新进来的连接都会创建一个 SocketChannel。  
<img width="1281" alt="image" src="https://github.com/CharlesChen1991/netty/assets/25970916/3883fc7f-c7fd-4d64-a335-1c987d3b6fd6">  
### 缓冲区 Buffer
发送给一个通道的所有数据都必须首先放到缓冲区中，同样地，从通道中读取的任何数据都要先读到缓冲区中。也就是说，不会直接对通道进行读写数据，而是要先经过缓冲区。缓冲区实质上是一个数组，但它不仅仅是一个数组。缓冲区提供了对数据的结构化访问，而且还可以跟踪系统的读/写进程。缓冲区包括以下类型:
* ByteBuffer
* CharBuffer
* ShortBuffer
* IntBuffer
* LongBuffer
* FloatBuffer
* DoubleBuffer
### 缓冲区状态变量
* capacity: 最大容量；
* position: 当前已经读写的字节数；
* limit: 还可以读写的字节数。
状态变量的改变过程举例:
① 新建一个大小为 8 个字节的缓冲区，此时 position 为 0，而 limit = capacity = 8。capacity 变量不会改变，下面的讨论会忽略它。
![image](https://github.com/CharlesChen1991/netty/assets/25970916/2e3d6df1-78b7-4233-82e1-ad294609781a)
② 从输入通道中读取 5 个字节数据写入缓冲区中，此时 position 移动设置为 5，limit 保持不变。
![image](https://github.com/CharlesChen1991/netty/assets/25970916/e46d86c5-0daa-430d-bb71-469bc6e13e83)
③ 在将缓冲区的数据写到输出通道之前，需要先调用 flip() 方法，这个方法将 limit 设置为当前 position，并将 position 设置为 0。
![image](https://github.com/CharlesChen1991/netty/assets/25970916/29cbd2ff-7f3b-4513-88ac-87f9cd48c27d)
④ 从缓冲区中取 4 个字节到输出缓冲中，此时 position 设为 4。
![image](https://github.com/CharlesChen1991/netty/assets/25970916/28562303-fb70-4954-a899-cf12a25a26ad)
### 选择器
NIO 实现了 IO 多路复用中的 Reactor 模型，一个线程 Thread 使用一个选择器 Selector 通过轮询的方式去监听多个通道 Channel 上的事件，从而让一个线程就可以处理多个事件。通过配置监听的通道 Channel 为非阻塞，那么当 Channel 上的 IO 事件还未到达时，就不会进入阻塞状态一直等待，而是继续轮询其它 Channel，找到 IO 事件已经到达的 Channel 执行。因为创建和切换线程的开销很大，因此使用一个线程来处理多个事件而不是一个线程处理一个事件具有更好的性能。应该注意的是，只有套接字 Channel 才能配置为非阻塞，而 FileChannel 不能，为 FileChannel 配置非阻塞也没有意义。
![image](https://github.com/CharlesChen1991/netty/assets/25970916/43bbf676-ef22-437b-96c8-854b3d8a15c8)

### 代码例子
```
package javaio;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.ServerSocket;
import java.nio.ByteBuffer;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.channels.ServerSocketChannel;
import java.nio.channels.SocketChannel;
import java.util.Iterator;
import java.util.Set;

/**
 * BIO的问题其实不用多说了，因为在使用BIO时，主线程会进入阻塞状态，这就非常影响程序的性能，不能充分利用机器资源。但是这样就会有人提出疑问了，那我使用多线程不就可以了吗？
 * <p>
 * 但是在高并发的情况下，会创建很多线程，线程会占用内存，线程之间的切换也会浪费资源开销。
 * <p>
 * 而NIO只有在连接/通道真正有读写事件发生时(事件驱动)，才会进行读写，就大大地减少了系统的开销。不必为每一个连接都创建一个线程，也不必去维护多个线程。
 * <p>
 * 避免了多个线程之间的上下文切换，导致资源的浪费。
 * <p>
 * Created by charles on 2023/6/4.
 */
public class NIOServer {

    public static void main(String[] args) throws IOException {

        /*创建选择器*/
        Selector selector = Selector.open();

        /*将通道注册到选择器上*/
        /*通道必须配置为非阻塞模式，否则使用选择器就没有任何意义了，
            因为如果通道在某个事件上被阻塞，那么服务器就不能响应其它事件，必须等待这个事件处理完毕才能去处理其它事件，显然这和选择器的作用背道而驰。
            在将通道注册到选择器上时，还需要指定要注册的具体事件，
            主要有以下几类:
            SelectionKey.OP_CONNECT
            SelectionKey.OP_ACCEPT
            SelectionKey.OP_READ
            SelectionKey.OP_WRITE
         */
        ServerSocketChannel ssChannel = ServerSocketChannel.open();
        ssChannel.configureBlocking(false);
        ssChannel.register(selector, SelectionKey.OP_ACCEPT);

        ServerSocket serverSocket = ssChannel.socket();
        InetSocketAddress address = new InetSocketAddress("127.0.0.1", 10000);
        serverSocket.bind(address);

        /*死循环非阻塞监听事件*/
        while (true) {
            int num = selector.select();
            System.out.println("num = " + num);
            Set<SelectionKey> keys = selector.selectedKeys();
            Iterator<SelectionKey> keyIterator = keys.iterator();
            while (keyIterator.hasNext()) {
                SelectionKey key = keyIterator.next();
                if (key.isAcceptable()) {
                    System.out.println("got one acceptable ");
                    ServerSocketChannel acceptableChannel = (ServerSocketChannel) key.channel();
                    // 服务器会为每个新连接创建一个 SocketChannel
                    SocketChannel readableChannel = acceptableChannel.accept();
                    readableChannel.configureBlocking(false);
                    // 这个新连接主要用于从客户端读取数据,注意这里用了同一个selector监听!!!
                    readableChannel.register(selector, SelectionKey.OP_READ);
                } else if (key.isReadable()) {
                    System.out.println("got one readable ");
                    SocketChannel sChannel = (SocketChannel) key.channel();
                    System.out.println(readDataFromSocketChannel(sChannel));
                    sChannel.close();
                }
                keyIterator.remove();
            }
        }

    }

    private static String readDataFromSocketChannel(SocketChannel sChannel) throws IOException {
        ByteBuffer buffer = ByteBuffer.allocate(1024);
        StringBuilder data = new StringBuilder();
        while (true) {
            buffer.clear();
            int n = sChannel.read(buffer);
            if (n == -1) {
                System.out.println("no data");
                break;
            }
            buffer.flip();
            int limit = buffer.limit();
            char[] dst = new char[limit];
            for (int i = 0; i < limit; i++) {
                dst[i] = (char) buffer.get(i);
            }
            data.append(dst);
            buffer.clear();
            if (limit < 1024) {
                break;
            }
        }
        return data.toString();
    }
}

```
### Reactor 模式
IO 多路复用结合线程池，就是 Reactor 模式的基本设计思想：
* Reactor 模式， 通过一个或多个输入同时传递给服务处理器（ServiceHandler）的模式（基于事件驱动）
* 服务器端程序处理客户端传来的多个请求，并将它们同步分派到相应的处理线程，因此 Reactor 模式也叫 Dispatcher 模式
* Reactor 模式使用IO多路复用监听事件，收到事件后，分发给某个线（进程），这点就是网络服务器高并发处理的关键
![image](https://github.com/CharlesChen1991/netty/assets/25970916/290589fc-642a-4a53-a7f8-3a9e57122627)

细化实现方式的话有三种
**1. 单Reactor-单线程**
**2. 单Reactor-多线程**
**3. 主从Reactor-多线程**

下面给出这三种场景的架构方式：
### 单Reactor-单线程
![image](https://github.com/CharlesChen1991/netty/assets/25970916/e6e06d73-0ea8-4cf2-b5b2-ff543593017a)
> **方案说明：**
> 1. Select 是前面I/O复用模型介绍的标准网络编程API，可以实现应用程序通过一个阻塞对象监听多路连接请求；
> 1. Reactor 对象通过 Select 监控客户端请求事件，收到事件后通过 Dispatch 进行分发；
> 1. 如果是建立连接请求事件，则由 Aceptor 通过 accept 处理连接请求，然后创建一个 Handler 对象进行连接完成后的后续业务处理；
> 1. 如果不是建立连接事件，则 Reactor 会分发调用连接对应的 Handler 来响应；
> 1. Handler 会完成 Read -> 业务处理 -> Send 的完整业务流程。
> **优点**
> 模型简单，所有处理都在一个线程中完成，没有多线程上下文切换的开销，没有进程通信及锁竞争的问题
> **缺点**
> 只有一个线程，无法完全发挥多核 CPU 的性能，造成浪费
> Handler 在处理某个连接上的业务时，整个进程无法处理其他连接事件，容易导致性能瓶颈
> 一旦 Reactor 线程意外中断或者跑飞，可能导致整个系统通信模块不可用，无法接收和处理外部消息，造成节点故障 
> **适用场景**
> 客户端数量有限，业务处理非常快速，例如 Redis 就是使用单 Reactor 单线程模型

### 单Reactor多线程
![image](https://github.com/CharlesChen1991/netty/assets/25970916/07a4a066-ea79-41a5-af8b-b2c4c5c67178)

> **工作流程**
> 1. Reactor对象通过select监听客户端请求事件，收到事件后，通过dispatch进行分发。
> 1. 如果建立连接请求，则Acceptor通过accept处理连接请求，然后创建一个Handler对象处理完成连接后的各种事件。
> 1. 如果不是连接请求，则由reactor分发调用连接对应的handler来处理。
> 1. handler只负责相应事件，不做具体的业务处理，通过read读取数据后，会分发给后面的worker线程池的某个线程处理业务。
> 1. worker线程池会分配独立线程完成真正的业务，并将结果返回给handler。
> 1. handler收到响应后，通过send分发将结果返回给client。  
> **优点**  
> 可以充分利用多核 CPU 的处理能力，使 Reactor 更专注于事件分发工作，提升整个应用的吞吐  
> **缺点**  
> 多线程环境下数据共享和访问比较复杂，子线程完成业务处理后把结果传递给主线程 Handler 进行发送，需要考虑共享数据的互斥和保护机制 
> Reactor 主线程单线程运行，承担所有事件的监听和响应，高并发场景下会成为性能瓶颈  

### 主从Reactor-多线程
![image](https://github.com/CharlesChen1991/netty/assets/25970916/3cd69d20-51c2-4a31-af91-fee84ed4857c)
> **方案说明：**

> 1. Reactor 主线程 MainReactor 对象通过 select 监听连接事件，收到事件后，通过 Acceptor 处理连接事件；
> 1. 当 Acceptor 处理连接事件后，MainReactor 将连接分配给 SubReactor；
> 1. Subreactor 将连接加入到连接队列进行监听，并创建 Handler 进行各种事件处理；
> 1. 当有新事件发生时，SubReactor 就会调用对应的 Handler 进行处理；
> 1. Handler 通过 read 读取数据，分发给后面的 Worker 线程进行处理；
> 1. Worker 线程池分配独立的 Worker 线程进行业务处理，并返回结果；
> 1. Handler 收到响应的结果后，再通过 send 将结果返回给 Client；
> 1. Reactor 主线程可以对应多个 Reactor 子线程，即 MainRecator 可以关联多个 SubReactor。 
> 
> 相比第二种模型，它将 Reactor 分成两部分： 
> 1. MainReactor 只用来处理网络IO连接建立的操作，并将建立的连接指定注册到 SubReactor 上
> 1. SubReactor 负责处理注册其上的连接的事件，完成业务处理，通常 SubReactor 个数可与CPU个数等同
> 这种 Reactor 实现模型使用非常广泛，比较著名的如 Kafka 主从多线程模型的支持， Nginx 主从 Reactor 多进程模型，Memcached 主从多线程，Netty 主从多线程模型的支持。
其主要优点如下：
> 1. MainReactor 与 SubReactor 的数据交互简单，MainReactor 只需把新连接交给 SubReactor，SubReactor 无需返回数据
> 1. MainReactor 与 SubReactor 主从职责明确，MainReactor只负责接收新连接，SubReactor 负责完成后续的业务处理




