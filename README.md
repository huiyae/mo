#创建文件夹
	mkdir /usr/local/elasticsearch
# 上传到/usr/local/es目录下，执行解压命令
	tar -zxvf elasticsearch-7.8.0.tar.gz -C /usr/local/elasticsearch
#
	sudo useradd es
#
	sudo passwd es
#编辑文件
vi usr/local/elast#编辑文件
vi usr/local/elast/elasticsearch-7.8.0/config/elasticsearch.yml
#设置参数
node.name: node-1
path.data: ./data #数据存放路径
path.log: ./log #日志存放路径
network.host: 0.0.0.0 #本机IP地址（设置可以访问的ip地址）
http.port: 9200 #es暴露对外的端口
/elasticsearch-7.8.0/config/elasticsearch.yml
#设置参数
node.name: node-1
path.data: ./data #数据存放路径
path.log: ./log #日志存放路径
network.host: 0.0.0.0 #本机IP地址（设置可以访问的ip地址）
http.port: 9200 #es暴露对外的端口
