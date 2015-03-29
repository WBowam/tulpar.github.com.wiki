Date: 2015-03-29   
Title: TLCL 看书笔记(1)   
Tags: TLCL     
Category: Reading

###### 声明：
>这不是shell入门文章，  
这不是TLCL(The Linux Command Line)评语，  
这甚至不是逻辑清晰的文章，  
是的，本文逻辑会很混乱，  
因为这是我的看书笔记．   
仅供本人日后翻阅，因此本文会有很多胡言乱语，只有本人能看懂．  
欢迎吐槽，请先绕过！   

***

### 1. TLCL
* [The Linux Command Line](http://book.douban.com/subject/6806862/)
* 作者: William E. Shotts, Jr. 
* ![TLCL](http://tulparblog.qiniudn.com/blogtlcl1.jpg)

### 笔记开始
>`cd ~{username}`更改工作目录到用户主目录．

（一直用~，但不知道这个的全称）

>Linux 没有“文件扩展名”的概念，不像其它一些系统。

 这个以前没有想到过

>ls ~ /usr

可以传两个以上的目录，，好神奇

>有充分的理由证明，ls 可能是用户最常使用的命令。

之前注意到，自己有一些习惯，如在命令行下无意识中打ls，在vi中保存生疏命令

>ls 命令的“-l”选项，则结果以长模式输出。

“l” 选项产生长格式输出，“t”选项按文件修改时间的先后来排序。

##### ls 命令常用的参数
```
-l 选项产生长格式输出
-t 选项按文件修改时间的先后来排序。
-a 列出目录下的所有文件，包括以 . 开头的隐含文件。
-s 在每个文件名后输出该文件的大小。
```
ls命令比较复杂的用法，可参看[每天一个linux命令(1)：ls命令](http://www.cnblogs.com/peida/archive/2012/10/23/2734829.html)

>Linux，有个普遍的观念就是“任何东西都是一个文件”。 随着课程的进行，我们将会明白这句话的真谛。

其他系统不是这样的吗，怎么个不这样法