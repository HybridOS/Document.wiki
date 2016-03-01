配置Orache JDK 1.6 for android-4.4 
===
 Download from [baidu cloud](http://pan.baidu.com/s/1skgbiTf) or [oracle offical](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase6-419409.html) 

### Install安装Oracle JDK

(1) 创建java目录
```
$ sudo mkdir -p /usr/local/java
```

将你下载的jdk-6u45-linux-x64.bin拷贝至/usr/local/java目录
```
$ cd /usr/local/java
$ sudo cp /home/zhongtian/Downloads/jdk-6u45-linux-x64.bin .
```

(2) 解压bin文件：
```
$ sudo chmod +x jdk-6u45-linux-x64.bin
$ sudo ./jdk-6u45-linux-x64.bin
$ sudo rm -rf jdk-6u45-linux-x64.bin
```

### Config 配置Orache JDK

(1) 配置JAVA_HOME和PATH环境```$ sudo vi /etc/profile ```件的末尾加上如下部分：
```
JAVA_HOME=/usr/local/java/jdk1.6.0_45
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
export JAVA_HOME
export PATH
```

(2) 配置ubuntu的JDK和JRE的位置
```
$ sudo update-alternatives --install "/usr/bin/java" "java" "/usr/local/java/jdk1.6.0_45/bin/java" 1
$ sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/local/java/jdk1.6.0_45/bin/javac" 1
$ sudo update-alternatives --install "/usr/bin/jar" "jar" "/usr/local/java/jdk1.6.0_45/bin/jar" 1
$ sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/local/java/jdk1.6.0_45/bin/javaws" 1
$ sudo update-alternatives --install "/usr/bin/javadoc" "javadoc" "/usr/local/java/jdk1.6.0_45/bin/javadoc"  1
```

(3) 配置Oracle为系统默认JDK/JRE
```
$ sudo update-alternatives --set java /usr/local/java/jdk1.6.0_45/bin/java
$ sudo update-alternatives --set javac /usr/local/java/jdk1.6.0_45/bin/javac
$ sudo update-alternatives --set jar /usr/local/java/jdk1.6.0_45/bin/jar
$ sudo update-alternatives --set javaws /usr/local/java/jdk1.6.0_45/bin/javaws
$ sudo update-alternatives --set javadoc /usr/local/java/jdk1.6.0_45/bin/javadoc

```

配置完成后，执行如下命令使其立即生效。
```
$ source /etc/profile
```


再次执行”```java -version```“显示如下：
```
dennis@dubuntu1404:~$ java -version
java version “1.6.0_45”
Java(TM) SE Runtime Environment (build 1.6.0_45-b06)
Java HotSpot(TM) 64-Bit Server VM (build 20.45-b01, mixed mode)
```