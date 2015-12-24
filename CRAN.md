# Setup CRAN
1) Download CRAN environment from [here](http://cran.us.r-project.org/)<br>
2) After running environment copy and past Clojure-R integration function from [here](https://github.com/thezon/Clojure-R/blob/master/cran-int.R)<br>
Function has default parameters: port<-3131 server<-"localhost" param<-"cljin" which coincides with web services default <br>
3) To begin session type "clojure()" on the CRAN command line

# Setup Clojure web service
1) Download Clojure-R Jar [here](https://github.com/thezon/Clojure-R)(compile if required) <br>
2) Place JAR in same directory as CRAN<br>
2) Set configuration file "clojure-R-config.properties" to:<br> 
{:instance :serv}<br>
3) set configuration file "service-config.properties" to: <br>
{:server "localhost"
:port 3131
:param-name "cljin"}<br>