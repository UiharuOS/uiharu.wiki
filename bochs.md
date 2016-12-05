## bochs

> Bochs is a highly portable open source IA-32 (x86) PC emulator written in C++, that runs on most popular platforms. 

+ [官网](http://bochs.sourceforge.net/)

## bochs 下载编译安装

+ [下载地址](https://sourceforge.net/projects/bochs/files/bochs/)

解压压缩包:

    $ tar -zxvf bochs-version.tar.gz

编译:

    $ cd bochs
    $ ./configure --prefix=/abspath/to/bochs/ --enable-debugger --enable-disasm --enable-iodebug --enable-x86-debugger --with-x --with-x11

使用bochs的好处在于可以很方便的debug

## bochs 配置文件

+ [uiharu的bochs配置](https://github.com/UiharuOS/uiharu/blob/master/bochs/bochsrc.disk)

### 比较重要的几项配置

+ [CPU配置](https://github.com/UiharuOS/uiharu/blob/master/bochs/bochsrc.disk#L188)
+ [内存分配配置](https://github.com/UiharuOS/uiharu/blob/master/bochs/bochsrc.disk#L1226)
    - 可以在boot_loader中通过bios 0x15中断检测出
+ [硬盘配置](https://github.com/UiharuOS/uiharu/blob/master/bochs/bochsrc.disk#L719)
    - 这里设置的是ata0-master也就是主盘

### 创建bochs磁盘

    $ cd bochs
    $ ./bin/bximage
    -> hard disk(hd)
    -> flat mode
    -> 60MB size
    -> hd60M.img 名称

后面可以使用dd命令, 写入到磁盘

### bochs常用debug选项(目前)

+ **show call**: 显示所有函数调用
+ **show mode**: 显示CPU工作模式变化(实模式和保护模式之间切换)
+ **show int**: 显示所有中断调用(外部、内部)
+ **pb <physical_address>**: 给物理地址设断点
+ **info gdt**: 查看gdt表的变化
+ **info tab**: 查看分页情况

### bochs启动

    $ cd bochs
    $ ./bin/bochs -f bochsrc.disk