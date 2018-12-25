# 简介
>1. Unix：
是一个强大的多用户、多任务操作系统。 于1969年在AT&T的贝尔实验室开发。 UNIX的商标权由国际开放标准组织（The Open Group）所拥有。 UNIX操作系统是商业版，需要收费，价格比Microsoft Windows正版要贵一些。
>2. Linux：
是基于Unix的
Linux是一种自由和开放源码的操作系统，存在着许多不同的Linux版本，但它们都使用了Linux内核。Linux可安装在各种计算机硬件设备中，比如手机、平板电脑、路由器、台式计算机。
>3. 应用：
服务器系统 Web应用服务器、数据库服务器、接口服务器、DNS、FTP等等； 
嵌入式系统 路由器、防火墙、手机、PDA、IP 分享器、交换器、家电用品的微电脑控制器等等，
高性能运算、计算密集型应用 Linux有强大的运算能力。
桌面应用系统
移动手持系统
# 虚拟机
>1. 定义：一台虚拟的电脑.
>2. 虚拟机软件：
>> VmWare		:收费的.
>> VirtualBox	:免费的.
# 分区
>1. 分区类型：
>>* 主分区：最多只能有4个。
>>* 扩展分区：最多只能有一个，主分区加扩展分区最多有4个，不能写入数据只能包含逻
			辑分区；
>2. 示意图：
> ![分区示意图](https://github.com/hailong93/bigdata/blob/master/pichers/redBlackAddNewNodeFlew.png)
# 格式化
>1. 定义：
> 格式化（高级格式化）又称逻辑格式化，指根据用户选定的文件系统（如：FAT6，FAT32，NTFS,EXT2，EXT3，EXT4）在磁盘的特定区域写入特定数据，在分区中画出一片用于文件的分配表、目录表等用于文件管理的磁盘空间。
# 硬件设备文件名：
| 硬件 | 设备文件名 |
|- |- |
| IDE硬盘 |	/dev/hd[a-d] |
| SCSI/SATA/USB硬盘	 | /dev/sd[a-p] |
| 光驱	| /dev/sdrom或/dev/hdc |
| 软盘	| /dev/fd[0-1] |
| 打印机(25针)	| /dev/lp[0-2] |
| 打印机（USB）	| /dev/usb/lp[0-15] |
| 鼠标	| /dev/mouse |	

# 分区设备文件名
>1. /dev/hda1   (IDE硬盘接口)
>2. /dev/sda1	(SCSI或者SATA硬盘接口)
>3. 注意：
>> 1,2,3,4只能给主分区使用，逻辑分区从5开始。
 
# 挂载
>1.	定义：把目录与分区链接起来的过程。其中目录称为挂载点。
>
>2.	必须的分区：/（根分区）、swap分区（交换分区，内存的2倍，虚拟内存）
>
>3. 推荐分区：/boot(启动分区，200mb左右)
#  常见问题
>1. 如果执行ifconfig命令时只有lo信息，没有网卡信息：
>>执行ifconfig eth0 up 命令.
>
>2. 如果网卡信息中没有ip的信息：
>>执行dhclient eth0 命令
>>配置网卡的配置文件路径：/etc/sysconfig/network-scripts/ifcfg-eth0
>
>3. 解决克隆后eth0网卡不见得问题：
>> 修改：/etc/sysconfig/network-script/ifcfg-eth0  （删掉UUID，HWADDR,修改ip）
	rm -rf   /etc/udev/rules.d/70-persistent-net.rules  
	或者修改这个文件,把eth1的物理地址复制给eth0,然后删掉eth1的配置
	重启。
>4. 解决linux中安装jdk版本不一致的问题
>>which java ——查看默认的jdk安装路径，加入出来的是：/usr/bin/java

>>cd /usr/bin——-进入usr目录下的bin目录下

>>sudo rm -rf java ———删除默认的java

>>sudo ln -s $JAVA_HOME/bin/java /usr/bin/java——–将自己安装的java链接到默认java安装路径下

>>Java -version ——-检测是否成功
# 常用命令
## 基本命令的概念
>分为内容命令和外部命令。内部命令就是linux内置好的命令，可以直接使用。外部命令就是安装的一些软件等。
>1. type 命令类型
>> shell builtin:这就是说明echo是一个内部命令。
>2. file  文件类型
>>![file命令](https://github.com/hailong93/bigdata/blob/master/pichers/redBlackAddNewNodeFlew.png)
>>是一个二进制执行文件
>3. help  内部命令清单，附带语法格式描述
>>内部命令可以同help命令来学习。
>4. man :帮助手册manual
>>yum install man man-pages –y

>>**用法**：
>>>1.	用户命令(/bin,/usr/bin,/usr/local/bin)
>>>2.	系统调用 （man 2 read）--相关内核态，用户态
>>>3.	库用户
>>>4.	特殊文件(设备文件)
>>>5.	文件格式(配置文件的语法)
>>>6.	游戏
>>>7.	杂项（Miscellaneous）
>>>8.	管理命令(/sbin,/usr/sbin,/usr/local/sbin)
## 文件系统相关命令
> 1. df：显示磁盘使用情况
>> df -h
> 2. du：显示文件系统使用情况
>>du -sh

>>du -a
> 3. ls：显示目录
>> ls -alhrt
> 4. cd：切换工作目录
> 5. pwd：显示当前工作目录
> 6. mkdir：创建目录
>>mkdir -p ./a/b/c

>>mkdir a/{1,2,3}dir
 
 
> 7. rm：删除
>>rm -f

>>rm -rf /
> 8. cp：拷贝
>>cp /etc/{profile,inittab} ./

>>cp -r ./a ./new

>>cp -l  cp -s
> 9. mv：移动
> 10. ln：链接
>>格式：ln [变量] [原文件] [目标文件]

## 功能：生成链接文件
>* 变量：-s:   生成软链接（不加就生成硬链接）

>硬链接：
>>*	拥有相同的i节点和存储block块，可以视为一个文件。
>>*	可通过i节点识别
>>*	不能跨分区
>>*	不能针对目录使用

>软链接：
>>*	类似于widows的快捷方式
>>*	软链接拥有自己的i节点和block块，但数据块中只保存原文件的文件名和i节点号并没有实际的文件数据。
>>*	软链接的权限都为rwxrwxrwx
>>*	修改任意文件另一个都会改变
>>*	删除原文件软链接将不能再使用。

> 11. stat   查看文件的元数据
> 12. touch  创建空文件/把已有的文件三个时间刷成同一时间
## 用户和组的操作命令
> uid :普通用户 500~60000

> groups:组
> 1. useradd [参数] oracle       添加用户
>> 指定uid: useradd –u 666 mysql
 
>> 指定组： useradd –g 0 mysql
 
> 2.	id 用户名           查看已有用户
> 3.	more /etc/passwd     查看已用的所有用户
> 4.	userdel -r mysql			删除用户
>> passwd 密码         添加密码
> 5.	修改用户： usermod [参数] 用户名
 
> 6.	添加组
>> groupadd –g 666 组名
 
> 7.	删除组
>> groupdel z666
> 8.	添加到某个组
>> gpasswd –a 用户名 组名
> 9.	chmod    修改文件的权限
> 10.	chown    修改属主属组信息
>> chown user01:share dir1;
> 11.	usermod   修改用户的原始信息
>> usermod –a –G mysql user01
## 2.3查看文件内容相关命令
> 1.  cat  从头到尾全量输出打印
> 2.  more  分屏显示，只能从上到下看一次
> 3.  less   分屏显示，可以上线往复看，b 向上一页，空格 向下一页
> 4.  head  看头几条数据
>> head -2 /etc/profile
> 5.	tail   看尾几行
>> tail -2 /etc/profile
>> tail –f
> 6.	管道 |  衔接两个命令的输出与输入，把前一个命令的输出结果作为第二个命令的输入
>> cat b.txt  |  head -3
> 7.	vi 命令
>* a.	打开文件
>> vim /path/to/somefile

>> vim +# :打开文件，并定位于第#行

>> vim +：打开文件，定位至最后一行

>> vim +/PATTERN 打开文件，定位至第一次被PATTERN匹配到的行的行首

>> :set nu  显示行号

>> ctrl+a 光标移动到最前面

>* b.	关闭文件
首先是末行模式：
	:q  退出  没有动过文件
:wq 保存并退出   动过了，不后悔
:q! 不保存并退出  动过了，后悔了
:w 保存
:w! 强行保存
:wq --> :x
	   编辑模式：
		ZZ: 保存并退出   不需要冒号
c.	模式
编辑模式：按键具有编辑文本功能：默认打开进入编辑模式
输入模式：按键本身意义
末行模式：接受用户命令输入
模式之间的切换：
	编辑-->输入：
		i: 在当前光标所在字符的前面，转为输入模式；
	a: 在当前光标所在字符的后面，转为输入模式；
	o: 在当前光标所在行的下方，新建一行，并转为输入模式；
 O：在当前光标所在行的上方，新建一行，并转为输入模式；	
	I：在当前光标所在行的行首，转换为输入模式
	A：在当前光标所在行的行尾，转换为输入模式
		输入-->编辑：ESC
		编辑-->末行：：
		末行-->编辑：ESC
d.	编辑模式下的相关命令
移动光标：
	字符：h: 左；j: 下；k: 上；l: 右
	单词：
		w: 移至下一个单词的词首
e: 跳至当前或下一个单词的词尾	
b: 跳至当前或前一个单词的词首
		行内：
			0: 绝对行首
^: 行首的第一个非空白字符
$: 绝对行尾
		行间：
			G:文章末尾
3G:第3行
gg:文章开头
		翻屏：ctrl：f，b
	  删除命令：
		删除&替换单个字符：
			x:删除光标位置字符
3x:删除光标开始3个字符
r:替换光标位置字符
		删除命令 ： d
			dw(删除一个单词)，dd(删除一行)，dG(删除光标所在行及以下的所有行) ,dgg(删除光标所在行及以上所有行)
		复制粘贴&剪切：yw   yy   p
		撤销&重做
			u   撤销
ctrl+r  重做 撤销的操作
.  重复上一步的操作
e.	末行模式相关命令
set：设置
		set nu  number
set nonu nonumber
set readonly
/：查找
		/after
n，N
？向上查找
	  ！：执行命令：:!ls -l /
	   s查找并替换
			s/str1/str2/gi
/：临近s命令的第一个字符为边界字符：/，@，#
g：一行内全部替换
i：忽略大小写
		范围
			n：行号
.：当前光标行
+n：偏移n行
$：末尾行，$-3
%：全文
2.3文件搜索命令
2.21	locate命令
1.	格式：locate 文件名
2.	特点：
在后台数据库中按文件名搜索，速度快，只能按照文件名搜索。
3.	后台数据库所在位置：/var/lib/mlocate   更新频率默认为一天。
4.	手动更新数据库命令：updatedb
5.	配置文件：/etc/updatedb.conf
内容:PRUNE_BLND_MOUNTS = “yes”---- 开启搜索限制
     PRUNEFS     ---- 搜索时不搜索的文件系统
	 PRUNENAMES  ---- 不搜索的文件类型
	 PRUNEPATHS  ---- 不搜索的路径
2.22whereis 命令
1.	格式：whereis 命令名
2.	作用：搜索命令的所在位置
3.	变量：
-b：只查找可执行文件
-m：只查找帮助文件
2.23 which命令
1.	格式：which 命令名
2.	作用：搜索命令的所在位置，如果有别名就会显示。如果没有该命令，就会提示在path   
 变量下没有找到该命令。
3.	 path环境变量：定义的是系统搜索命令。
4.	显示path环境变量命令：echo $PATH
/usr/lib/qt-3.3/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin
2.24	find 命令
1.	格式： find [搜索范围] [搜索条件] 
2.	通配符：
*匹配任意内容
?匹配任意一个字符
[]匹配任意一个中括号内的字符
3.	eg:		find / -name “install.log*”
find /root -name “ab[cd]” ----搜索abc/abd
find /root -iname install.log ----不区分大小写
find /root -user root    ---- 按所有者搜
find /root -nouser   -----搜索没有所有者的文件
find /var/log/ -mtime +10  ---- 查找10前修改的文件
find . -size 25k
find . -size 10M
find . -inum 264200
find /etc -size +20k -a -size -50k
find /etc -size +20k -a -size -50k -exec ls -l {} \;
4.	变量：
-iname  不区分大小写
-user  按照所有者搜
-mtime 修改文件内容
-atime 文件的访问时间
-ctime 改变文件属性
-10  10天内修改文件
10  10天当天修改的文件
+10 10天前修改的文件
	-size 文件大小查
	Inum i节点查
	-a  (and)逻辑与
	-o  逻辑或
	-exec  （命令）{} \;    把前面的命令的执行结果交给后面的命令处理。
2.2.5 grep命令
	显示匹配行
		v：反显示
e：使用扩展正则表达式
	如：grep -r nameserver /etc   查找/etc目录或子目录下包含nameserver的所有行
	正则表达式：
		匹配操作符：
			\                    转义字符
. 	                 匹配任意单个字符
[1249a]，[^12],[a-k]   字符序列单字符占位
^                    行首
$                    行尾
\<,\>：\<abc         单词首尾边界
|                     连接操作符
(,)                    选择操作符
\n    	              反向引用
		重复操作符：
			?      	匹配0到1次。
*      	匹配0到多次。
+     	匹配1到多次。
{n}   	匹配n次。
{n,}  	匹配n到多次。
{n,m}      匹配n到m次。
		与扩展正则表达式的区别:grep basic
			\?, \+, \{, \|, \(, and \)
		匹配任意字符：.*
		
•	   51  grep "a" test
•	   52  grep  "a\{3\}"  test
•	   53  grep  "\<aaa"  test
•	   54  grep  "\<aaa\>"  test
•	   55  grep "b" test
•	   56  grep  "b\{2,3\}" test 
•	   59  grep "god" test
•	   60  grep "godgood" test
•	   61  grep "god*good" test
•	   62  grep "god.*good" test
•	   63  grep "god.*good.*god.*good" test
•	   64  grep "god.*good+" test
•	   65  grep "\(god.*good\)+" test
•	   66  grep "\(god\).*good.*\1" test
•	   67  grep "\(god\).*\(good\).*\1.*\2" test
•	   69  grep "\(god\).*\(good\).*\1.*\2" test
•	   70  grep "\(god\).*\(good\).*\2.*\1" test

2.4 与系统相关的命令
2.41修改主机名
1.	命令：vi/etc/sysconfig/network   （永久修改）
2.	内容：
NETWORKING=yes 
HOSTNAME=server01 
3. 临时修改：
hostname hadoop
2.42修改ip地址和主机名的映射关系
1.	vi /etc/hosts
2.43修改文件所属者和所属组
1.chown khl:khl aaa     只有root用户能执行
2.44 临时获得超级权限的命令
1. 为用户配置sudo权限：
用root用户编辑vi /etc/sudoers
在文件的如下位置为hadoop添加一行即可：
root     ALL=(ALL)    ALL
Hadoop  ALL=(ALL)    ALL
	这样就可以在系统级别的命令前加上sudo就可以执行了：
		eg:sudo useradd khl
2.45 系统时间
1. date
2. date +%Y-%m-%d (2017-01-02)
2.46 挂载外部存储设备到
1. mount
2.mount -t iso9660 -o ro /dev/cdrom /mnt/cdrom        将设备/dev/cdrom挂载到/mnt/cdrom
3.umount   解除挂载     umount /mnt/cdrom
2.47 统计文件或文件夹的大小
1. du -sh /mnt/Packages
2.47 查看磁盘空间大小
df -h
2.48 关机与重启
1. 关机：  halt
2. 重启：reboot
2.49 ssh免密登录
1. rsa
1. 比如说是A登录到B:
	* 在A上生成密钥对：    ssh-keygen    (有提示时回车即可)
	* 将A自己的公钥拷贝到B的授权列表文件authorized_keys中
           ssh-copy-id  B
2.使用ssh命令把文件从一台服务器传到另一台服务器。
scp 文件名  传文件的操作者@另一台服务器ip或主机名:拷贝到的路径
eg:scp install.log root@centos2:/home
2.	dsa
ssh-keygen –t dsa –P ‘’ –f ~/.ssh/id_dsa
cat id_dsa.pub >> authorized.keys
scp id_dsa.put shizhan01:`pwd`/shizhan05.pub
cat shizhan05.pub >> authorized.keys
2.410 后台服务管理
service network status  查看指定服务的状态
service network stop    停止指定服务
service network start    启动指定服务
service network restart  重启服务
service –status-all      查看系统中所有后台服务

设置系统自启配置：
  chkconfig    查看所有服务器自启配置	
  chkconfig iptables off 关掉指定服务的自动启动
  chkconfig iptables on 开启指定服务的自动启动
系统启动级别管理
  vi /etc/inittab
2.5操作文件的命令
1.	输出命令：echo “输出的内容”
2.	重定向命令向文件里输入内容(>)：
     echo “ni hao”> ni.txt       ----  会覆盖掉以前的内容
     echo “zui jin za yang”>> ni.txt    ---- 追加内容
3.	 vi命令
	快捷键：
			a    在光标后一位开始插入
			A    在该行的最后插入
            I     在该行的最后面插入
            gg    直接跳到文件的首行
            G     直接跳到文件的末行
            dd    删除行，如果   5dd  ,则一次性删除5行。
            yy    复制。3yy，则复制光标后的3行
            p     粘贴 
            v     进入字符选择模式
            ctrl+v 进入块选择模式
            shift+v 进入行选择模式
            %s/sad/88888888888（底行模式下使用）    用8888888全部替换sad
			/you    查找you，按n，查找下一个 按N查找上一个。
4.	文件权限的操作
  r: 可读（4）    w：可写（2）     x:可执行（1）
  第一组：表示这个文件的拥有和对它的权限。
  第二组：表示这个文件的所属组对它的权限。
  第三组：表示这个文件的其他用户对它的权限。
Chmod  g-rw haha.dat  ---修组的权限
Chmod -R 770 aaa      ---- 修改aaa文件夹及其里面内容的权限为770
5.	查看文件的内容
cat somefile     一次性将文件的内容全部输出
more somefile    可以翻页查看，下翻一页(空格)，上翻一页(b)，退出（q）
less somefile     可以翻页查看，下翻一页(空格)，上翻一页(b)，上翻一行(↑)，下翻一
行(↓)，可以搜索关键字(/keyword)
   tail -10  install.log   查看文件的尾部10行
   tail -f install.log    动态查看（跟踪文件的唯一标识inode）
   tail -F install.log    动态查看 (按照文件名来追踪)	
   head -10 install.log   查看文件的头十行信息。
6. 压缩解压缩的命令：
	gzip access.log     ---- access.log.gz
	gzip –d access.log.gz  ---解压文件
	tar –cvf myfirsttarball.tar aaa/  --打包
	tar –xvf myfirsttarball.tar  --解包
	tar –zcvf –my.tar.gz /somefile –-一次性打包并压
tar –zxvf –my.tar.gz –C 指定目录  ---一次性解压解包
2.6 软件包的安装
1. rpm
	0. 简介
		Redhat提供了rpm管理体系
已经编译的软件包：针对不同的平台系统编译目标软件包
操作系统维护安装信息
软件包包含依赖检查，但，还需人为解决
1.	先挂载
mkdir /mnt/ rhel
mount /dev/cdrom /mnt/cdrom
2.	安装软件包
rpm –ivh tigervnc-1.1.0-16.el6.centos.x86_64.rpm
3.	查看安装好包的命令
rpm –ql tigervnc
4.	查询
rpm -qa : 查询已经安装的所有包
rpm -q  PACKAGE_NAME: 查询指定的包是否已经安装
rpm -qi PACKAGE_NAME: 查询指定包的说明信息
rpm -ql PACKAGE_NAME: 查询指定包安装后生成的文件列表
rpm -qc PACEAGE_NEME：查询指定包安装的配置文件
rpm -qd PACKAGE_NAME: 查询指定包安装的帮助文件
rpm -q --scripts PACKAGE_NAME: 查询指定包中包含的脚本	
rpm -qf /path/to/somefile: 查询文件是由哪个rpm包安装生成的
		pm –qf 命令的绝对路径 如：/bin/ls
		如果某rpm包尚未安装，需查询其说明信息、安装以后会生成的文件
rpm -qpi /PATH/TO/PACKAGE_FILE
rpm -qpl
5.	删除已安装的软件
		pm –e tigervnc（软件名称）
3.	yum 
a)	简介
基于rpm包管理
提供rpm仓库
b)	将国外的yum 仓库源换成aliyun的参考官网(https://opsx.alibaba.com/mirror)
i.	mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
ii.	wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
iii.	yum clean all
iv.	yum makecache
c)	制作本地yum源
i.	cd /etc/yum.repos.d/
ii.	mkdir backup    mv C* ./backup
iii.	vim Centos.repo
[repo_id]
name=repo_name
enabled=1
gpgcheck=0
baseurl=file:///mnt/cdrom
d)	相关命令
i.	yum clean all
ii.	yum makecache
iii.	yum update
iv.	yum repolist    查看yum源
v.	yum install tigervnc 安装软件包
vi.	remove tigervnc   删除软件
vii.	yum list    查看软件列表
viii.	yum search 关键字   查找相关软件
ix.	yum info
x.	yum grouplist
xi.	yum groupinfo
xii.	yum groupinstall
xiii.	yum groupremove
xiv.	yum groupupdate
e)	实战中文显示，查看中文文档
yum 的 repo 变成aliyun  || 本地DVD
yum grouplist
yum groupinstall "Chinese Support"
echo $LANG
en_US.UTF-8
LANG=zh_CN.UTF-8
增加epel的repo：
http://mirrors.aliyun.com
epel>>>>>help
wget centos6.......
yum clean all
yum makecache
yum search man-pages
yum install man man-pages man-pages-zh-CN
【【【【 man bash 】】】】

2.7 网络管理
1. hostname   查看主机名
2. hostname ww.bsr.com   临时设置主机名
3. vim /etc/sysconfig/network  永久设置主机名
4. ifconfig eth0 192.168.100.100/24  临时修改ip地址
5. 永久修改IP地址
	a. setup    并且重启网络服务 service network restart
		临时激活网卡： ifup eth0
		临时关闭网卡:  ifdown eth0
	b. 修改网卡配置文件
		vi/etc/sysconfig/network-scripts/ifcfg-eth0
		重启网络服务生效
6.	查看某个端口是否使用中：
netstat –tulnp | grep 1158
2.8 权限管理
2.8.1 ugo权限
1. 查看UGO权限，使用： ll 或者ls -l
 
文件类型：
	d 目录
	- 普通文件
	p pipe
	s socket
	l link
	c char
	b block
ugo权限信息
3: 代表硬链接数
Root : 属主
Root : 属组
2048：大小
最后修改日期
r=4
w=2
x=1
2.8.2 suid/sgid,sticky权限
1. suid
给命令设置的权限
 
rws 中的s就代表设置了suid的权限。
如果设置了SUID，其他用户调用该命令的时候，用户的有效id为命令的属主id：
比如：使用hadoop 用户执行passwd命令修改了命令，即修改了/etc/passwd文件，就相当于使用root在修改。
2. sgid
	一般情况下都是设置给目录使用的，父目录跟随。
3. sticky  粘滞位
	设置方法：
		chmod o+t /tmp/test/
	防止普通用户的文件被其它用户进行修改或者删除。
2.9 字符串处理的命令
2.9.1 cut命令
1.	含义：显示切割的行数据
2.	用法：
f：选择显示的列
s：不显示没有分隔符的行
d：自定义分隔符
3.	如： cut –d ‘ ‘ –f1-3 a.txt      以空格进行切分，显示1到3列
2.9.2 sort 命令
1.	含义：排序文件的行
2.	用法：
n：按数值排序
r：倒序
t：自定义分隔符
k：选择排序列
u：合并相同行
f：忽略大小写
3.	例如：sort –t ‘ ‘ –k2 nr sort.txt   按照空格进行切分，并以第二列自然数排序倒序
2.9.3 wc命令
1.	统计数量
2.	用法  man wc
  -c, --bytes
              print the byte counts

       -m, --chars
              print the character counts

       -l, --lines
              print the newline counts

       --files0-from=F
              read input from the files specified by NUL-terminated names in file F; If F  is  -  then  read
              names from standard input

       -L, --max-line-length
              print the length of the longest line

       -w, --words
              print the word counts
3.		观察 wc –l sort.txt  和 cat sort.txt | wc –l  的区别
 
2.9.4 sed命令
1.	含义：行编辑器
2.	用法：
sed [options] 'AddressCommand' file ...
	-n: 静默模式，不再默认显示模式空间中的内容
	-i: 直接修改原文件
	-e SCRIPT -e SCRIPT:可以同时执行多个脚本
	-f /PATH/TO/SED_SCRIPT
	-r: 表示使用扩展正则表达式
3.	 command介绍
d: 删除符合条件的行；
p: 显示符合条件的行；
a \string: 在指定的行后面追加新行，内容为string
	\n：可以用于换行
i \string: 在指定的行前面添加新行，内容为string
r FILE: 将指定的文件的内容添加至符合条件的行处
w FILE: 将地址指定的范围内的行另存至指定的文件中; 
s/pattern/string/修饰符: 查找并替换，默认只替换每行中第一次被模式匹配到的字符串
g: 行内全局替换
i: 忽略字符大小写
s///: s###, s@@@	
	\(\), \1, \2
4.	Address介绍
可以没有
给定范围
查找指定行/str/
5.	实例
a)	在第一行后追加一行patato 4
 
b)	把所有的数字8替换成10 ：  sed 's\8\10\' sort.txt
c)	只把Apple的价格替换成10： ed 's@\(apple \)8@\110@' sort.txt 
d)	在Apple的和价格8的中间插入一个单词Nihao  : sed 's/\(apple \)\(8\)/\1Nihao \2/' sort.txt
6.	awk 命令
a)	简介
awk是一个强大的文本分析工具。
相对于grep的查找，sed的编辑，awk在其对数据分析并生成报告时，显得尤为强大。
简单来说awk就是把文件逐行的读入，（空格，制表符）为默认分隔符将每行切片，切开的部分再进行各种分析处理。
b)	语法
awk -F '{pattern + action}' {filenames}
	支持自定义分隔符
支持正则表达式匹配
支持自定义变量，数组  a[1]  a[tom]  map(key)
支持内置变量
ARGC               命令行参数个数
ARGV               命令行参数排列
ENVIRON            支持队列中系统环境变量的使用
FILENAME           awk浏览的文件名
FNR                浏览文件的记录数
FS                 设置输入域分隔符，等价于命令行 -F选项
NF                 浏览记录的域的个数（每行列的数量）
NR                 已读的记录数
OFS                输出域分隔符
ORS                输出记录分隔符
RS                 控制记录分隔符
支持函数
print、split、substr、sub、gsub
支持流程控制语句，类C语言
if、while、do/while、for、break、continue
c)	实例
i.	只是显示/etc/passwd的账户:CUT
awk -F':' '{print $1}' passwd
cut -d':' -f1 passwd
ii.	只是显示/etc/passwd的账户和账户对应的shell,而账户与shell之间以逗号分割, 而且在所有行开始前添加列名name,shell,在最后一行添加"end”(cut,sed)
awk -F':' 'BEGIN{print "name,shell"} {print $1","$7} END{print "end"}' passwd
cut -d':' -f1,7 passwd | sed 's/:/,/'|sed '1i\name,bash' | sed '$a\end'
iii.	搜索/etc/passwd有root关键字的所有行
awk -F':' '/root/{print $0} passwd
iv.	统计/etc/passwd文件中，每行的行号，每行的列数，对应的完整行内容
awk -F':' '{print NR"\t"NF"\t"$0}' passwd
v.	原始数据如下：0：manager，1：worker
 
vi.	统计每个人一月份的工资
awk '{split($3,date,"-"); if(date[2]=="01"){salary[$1]+=$5}} END{for(n in salary){print n"\t"salary[n]}}' salary
vii.	统计每个人一月份的工资并且把0,1代表的含义显示出来
awk '{split($3,date,"-"); if(date[2]=="01"){salary[$1]+=$5} if($2=="0"){job[$1]="M"}else{job[$1]="W"}} END{for(n in salary){print n"\t"job[n]"\t"salary[n]}}' salary
3.	网络配置 
3.1	局域网工作机制和网络地址配置

3.2	虚拟网络配置： 
1.	Nat模式：
 
2.	桥接模式：
 
3.	Hostonly模式：
虚拟机都连接在vmnet1网卡上，vmnet1就作为网关。Ip就根据它来配置。
缺点：虚拟机不能连外网。
3.3	linux中连不上外网设置
1.	确定虚拟机是桥接模式
2.	修改IP命令： vi/etc/sysconfig/network-scripts/ifcfg-eth0
3.	内容：
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes                #是否开机启用
BOOTPROTO=static(/none)          #ip地址设置为静态
IPADDR=170.20.10.11
NETMASK=225.225.225.0
GATEWAY=170.20.10.1	
DNS1=114.114.114.114
	      注意：如果是nat模式网关的设置必须和主机不一致才能上网；
4.	修改dns服务器vim /etc/resolv.conf
nameserver 114.114.114.114
5.	service network restart	
6.	ping www.baidu.com

