- rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
Tomcat İle Kurulumu:
1. http://openjdk.java.net/install/ yum install java-1.7.0-openjdk
2. http://newpush.com/2011/10/how-to-install-tomcat-6-on-rhel-6-or-centos-6/ yum -y install tomcat6 tomcat6-webapps tomcat6-admin-webapps
3. wget http://ftp.itu.edu.tr/Mirror/Apache/lucene/solr/4.2.1/solr-4.2.1.tgz
4. tar -xzvf solr-4.2.1.tgz
5. cd solr-4.2.1
6. cp -a example/solr /opt/
7. cp dist/solr-4.2.1.war /opt/solr/solr.war
8. chown tomcat:tomcat -R /opt/solr

Yolu ve XML Dosyası:

      cat > /usr/share/tomcat6/conf/Catalina/localhost/solr.xml 
      <?xml version="1.0" encoding="utf-8"?>
      <Context docBase="/opt/solr/solr.war" debug="0" crossContext="true">
        <Environment name="solr/home" type="java.lang.String" value="/opt/solr/" override="true"/>
      </Context>

      chkconfig tomcat6 on && service tomcat6 restart
      


- service tomcat6 start
- service tomcat6 status

Not:
Steps to get Solr up on Tomcat Server
Install Tomcat on your machine and make sure it is ready to start.
Install Solr4.0 distribution package apache-solr-4.0.0.zip and unzip it in your local directory like C:\apache-solr-4.0.0.
Make a folder with name solr-home in your local machine like C:\solr-home.
Go back to the solr distribution package that you downloaded C:\apache-solr-4.0.0. Have a peek inside the Examples folder. Copy all those files into the C:\solr-home folder.
Look into C:\solr-home\solr and you will see two folders with name collection1 and bin, copy these two folders a step up to C:\solr-home.
Look into C:\apache-solr-4.0.0\contrib\extraction in downloaded solr package and you will get a lib folder here , copy this folder to C:\solr-home.
Go to C:\apache-solr-4.0.0\dist and copy apache-solr-dataimporthandler-extras-4.0.0.jar, apache-solr-dataimporthandler-4.0.0.jar and apache-solr-cell-4.0.0.jar to C:\solr-home\lib
Create a file with name data-conf.xml  in C:\solr-home\collection1\conf and add your database details to it like


Kaynak:
* http://lucene.apache.org/solr/4_2_1/tutorial.html
* http://www.solrtutorial.com/solr-in-5-minutes.html
* http://www.mkyong.com/tomcat/tomcat-default-administrator-password/
* http://www.beingjavaguys.com/2013/01/if-you-want-to-configure-solr4.html

Jetty İle Kurulumu (Solr default olarak Jetty ile beraber geliyor.)
Kaynaklar:
* http://degreesofzero.com/article/19
* http://degreesofzero.com/article/22
* http://degreesofzero.com/article/32