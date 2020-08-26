
### Start Jenkins
```sh
java -jar jenkins.war
java -jar jenkins.war --httpPort=9090     #custom port
java -jar jenkins.war --httpPort=9090 --daemon --logfile=<path_to_logfile> --debug=5 --handlerCountMax=100 --handlerCountMaxIdle=20

```