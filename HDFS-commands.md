1.创建目录 
	hadoop fs -mkdir [-p] 路径/子目录名 （-p表示父目录不存在）

2.查看目录文件信息
	hadoop fs -ls [-d][-R] 路径
	-d：返回路径
              -R：显示子目录信息

3.创建空文件
	hadoop fs -touchz /bigdata2020/a.txt

4.删除文件或路径  
	删除文件：hadoop fs -rm 路径\文件名
	删除目录：hadoop fs -rm -r 路径\目录名
	删除两个文件：hadoop fs -rm  /bigdata2020/b.txt /bigdata2020/c.txt

5.查看文件内容
	hadoop fs -cat 路径\文件名

6.上传本地文件到hdfs中
	hadoop fs -put 本地系统路径\源文件名 目录路径\文件名
	hadoop fs -copyFromLocal 本地系统路径\源文件名 目录路径\文件名
	*注：若在目标路径中存在同名的文件，上传失败

7.文件复制
	hadoop fs -cp 路径\源文件 目标路径\目标文件名  （当路径一样时，视为改名）
	hadoop fs -cp /bigdata2020/b.txt /bigdata2020/other/a.txt  （路径不同视为复制）

8.文件移动
	hadoop fs -mv 路径/源文件名 目标路径/目标文件名 （当路径一样时，视为改名）
	hadoop fs -mv /bigdata2020/other/new.txt /bigdata2020/new.txt （路径不同视为移动，目标文件名可同可异）

9.文件下载
	hadoop fs -get 路径\源文件  本地系统目标路径\目标文件
	hadoop fs -copyToLocal 路径\源文件  本地系统目标路径\目标文件
	*注：若本地对应目录中存在同名文件，无法下载

10.hdfs多个文件合并后下载
	hadoop fs -getmerge 源文件1 源文件2  目标文件

11.将本地文件追加到hdfs文件后面
	hadoop fs -appendToFile 本地文件  目标文件