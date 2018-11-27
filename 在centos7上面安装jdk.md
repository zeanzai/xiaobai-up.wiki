1. 解压 
	tar zxf /opt/package/jdk-8u111-linux-x64.tar.gz -C /usr/setup
2. 设置环境变量
	vi /etc/profile 添加以下内容：
export JAVA_HOME=/usr/setup/jdk1.8.0_111
export JRE_HOME=$JAVA_HOME/jre
export CLASSPATH=./:$JAVA_HOME/lib:$JAVA_HOME/jre/lib
export PATH=$PATH:$JAVA_HOME/bin

3. 使环境变量生效
	source /etc/profile

4. 重启
	reboot