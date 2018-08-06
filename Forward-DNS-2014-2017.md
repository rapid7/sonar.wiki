From 2014-2017, Sonar produced studies of [DNS ANY](https://opendata.rapid7.com/sonar.fdns/) requests for all known DNS names in CSV format.  
The data format is a gzip-compressed CSV file. The fields consist of the DNS name, the record type, and the value of that record.  

An example of the data:

```
0-151.83-90.static-ip.oleane.fr,a,90.83.151.0
0-151.cablelink1.intercable.net,mx,20 mx3.mail.telumasp.net
0-151.cablelink1.intercable.net,mx,20 mx4.mail.telumasp.net
0-151.cubic.com,a,149.63.0.151
0-152-190-90.dyn.estpak.ee,soa,ns8.elion.ee hostmaster.elion.ee 2016110511 28800 7200 604800 86400
```

From 2017 until current time a different [JSON format](https://github.com/rapid7/sonar/wiki/Forward-DNS) was used.
