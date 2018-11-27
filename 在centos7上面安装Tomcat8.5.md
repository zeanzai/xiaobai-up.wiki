1. 解压文件<br />
`$ tar zxf apache-tomcat-8.5.32.tar.gz -C /usr/setup/`

2. 创建用户，并将home目录放置到安装目录下面<br />
`useradd -m -U -d /usr/setup/apache-tomcat-8.5.32 -s /bin/false tomcat`

3. 创建快捷方式<br />
`ln -s /usr/setup/apache-tomcat-* /usr/setup/latestTomcat`

4. 改变文件所属组和用户为Tomcat<br />
`chown -R tomcat: /usr/setup/apache-tomcat-*`
`chown -R tomcat: /usr/setup/latestTomcat`

5. 可执行状态<br />
`chmod +x /usr/setup/latestTomcat/bin/*.sh`

6. 创建/etc/systemd/system/tomcat.service文件<br />
	```shell
        // 添加以下内容
        [Unit]
        Description=Tomcat 8.5 servlet container
        After=network.target

        [Service]
        Type=forking

        User=tomcat
        Group=tomcat

        Environment="JAVA_HOME=/usr/setup/jdk1.8.0_111"

        Environment="CATALINA_BASE=/usr/setup/latestTomcat"
        Environment="CATALINA_HOME=/usr/setup/latestTomcat"
        Environment="CATALINA_PID=/usr/setup/latestTomcat/temp/tomcat.pid"

        ExecStart=/usr/setup/latestTomcat/bin/startup.sh
        ExecStop=/usr/setup/latestTomcat/bin/shutdown.sh

        [Install]
        WantedBy=multi-user.target
	```

7. 让创建的服务生效，然后启动Tomcat<br />
`systemctl daemon-reload`<br />
`systemctl start tomcat`<br />
`systemctl status tomcat`

8. 加入 automatically started at boot time<br />
`systemctl enable tomcat`

9. 开放端口<br />
`firewall-cmd --zone=public --permanent --add-port=8080/tcp`<br />
`firewall-cmd --zone=public --permanent --add-port=8005/tcp`<br />
`firewall-cmd --zone=public --permanent --add-port=8009/tcp`<br />
`firewall-cmd --reload`

10. 修改tomcat-users.xml配置文件<br />

```shell
vi /usr/setup/latestTomcat/conf/tomcat-users.xml

// 添加以下内容
<role rolename="manager-script"/>	
<user username="tomcat" password="tomcat" roles="manager-script"/>
```
11. 修改context.xml配置文件
```shell
vi /usr/setup/latestTomcat/webapps/manager/META-INF/context.xml

// 修改下面内容
<Context antiResourceLocking="false" privileged="true" >
	<!--  <Valve className="org.apache.catalina.valves.RemoteAddrValve" allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" /> --> 把这一行注释掉
	<Manager sessionAttributeValueClassNameFilter="java\.lang\.(?:Boolean|Integer|Long|Number|String)|org\.apache\.catalina\.filters\.CsrfPreventionFilter\$LruCache(?:\$1)?|java\.util\.(?:Linked)?HashMap"/>
</Context>
```