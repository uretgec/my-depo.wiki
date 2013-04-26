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

Kaynak:
* http://lucene.apache.org/solr/4_2_1/tutorial.html
* http://www.solrtutorial.com/solr-in-5-minutes.html
* http://www.mkyong.com/tomcat/tomcat-default-administrator-password/

Jetty İle Kurulumu (Solr default olarak Jetty ile beraber geliyor.)
Kaynaklar:
* http://degreesofzero.com/article/19
* http://degreesofzero.com/article/22
* http://degreesofzero.com/article/32
