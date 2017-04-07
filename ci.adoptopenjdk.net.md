In the event that jenkins crashes, use the following steps to bring it back online:

1. `ssh ubuntu@ci.adoptopenjdk.net`
2. `nohup sudo /usr/lib/jvm/java-8-oracle/bin/java -Djava.awt.headless=true -jar /usr/share/jenkins/jenkins.war --webroot=/var/cache/jenkins/war --httpPort=8080`
3. exit your shell