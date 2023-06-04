# Java IO
![image](https://github.com/CharlesChen1991/netty/assets/25970916/29db6a20-6980-479a-9b0f-0b8a377f4b08)
本文会结合Netty来对java IO 相关知识进行较为完整的讲解,整个介绍脉络为：
* Java IO
> * 概述
> * 从传输方式的划分：Stream/Reader
> * 从数据格式的划分：file/array/pipe/data/buffer/print/object/transfer
> * Java IO的代码理解-装饰者模式
> * 网络IO概况
* Java NIO 
> * 概述
> * 缓冲区（Buffer）
> * 通道（Channel）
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
