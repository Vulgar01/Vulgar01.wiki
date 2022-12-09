
1.查看当前工作目录：pwd
### 
2.一次性创建多个目录 :mkdir  -p /root/work/abc/def           
		     mkdir /root/work/abc  /root/work/abc/def

3.删除非空目录(逐个提示，输入y删除) rm -r /root/work/abc
	        (不进行交互操作，删除之前不用提示)  rm -rf /root/work/abc

4.递归删除空目录  rmdir -p  abc/def/lmn
   无交互删除空目录      rmdir  路径/要删除目录

5.删除文件 rm /root/work/a.txt

6.文件或目录重命名 mv /root/work/abc/a.txt    /root/work/abc/abc.txt （文件）
		mv /root/work/abc /root/work/ab1  （目录）

7.显示指定目录  
	ls 路径/目录	
	ls -a ab1      显示包括隐含文件、隐含目录（以"."开始命名）的所有文件和子目录
	ls -R ab1      显示目录中子目录的所有信息
	ls -l def        按长格式显示详细信息==>   -rw-r--r--. 1 root root 0 Sep  8 19:13 abc.txt
  文件的信息（显示该文件的名称等信息）
	ls 路径/文件名

8.复制文件
	同目录下为改名操作  cp /root/work/ab/def/a1.txt /root/work/ab/def/a2.txt
	省略目标文件名，相当于不改名复制   cp /root/work/abc.txt  /root/work/lmn/
	改名复制   cp /root/work/abc.txt  /root/lmn/abc1.txt 
	使用通配符 进行一次多个复制 cp /root/lmn/*.txt   /root/pic/  (*任意多个  ？只匹配一个)

9.复制目录  cp -r lmn/*.*  temp/  将lmn目录中的所有内容复制到temp中，temp目录下不会创建lmn目录
	   cp -r lmn  temp/     将lmn以及lmn中的所有内容复制到temp目录中，temp目录会创建lmn目录
	   cp -r /test/user	/test/u  将user中所有内容复制到test下并重命名为u

10.输入重定向 <
	从文件中读取部分内容  head< flie

11.输出重定向【>>(追加) 和>(覆盖改写)】
	cat /etc/sysconfig/network-scripts/ifcfg-ens33 > /root/work/wangka.txt  将ifcfg-ens33文件内容以覆盖方式写入wangka.txt

