Project Sonar produces a [Forward DNS](https://scans.io/study/sonar.fdns) dataset every two weeks. This data is created by extracting domain names from a number of sources and then sending an ```ANY``` query for each domain. The sources used to build the list of domains include:
 * Reverse DNS (PTR) Records
 * Common Name and SubjectAltName fields from SSL Certificates
 * HTML elements and Location headers seen in HTTP responses
 * Zone files from COM, INFO, ORG, NET, BIZ, and INFO TLDs
 * Zone files from gTLDs

The data format is a gzip-compressed CSV file. The fields consist of the domain name, record type, and record value. The command below grabs the first 10 entries from the 2014-12-20 FDNS dataset. The dataset continues to grow as new sources of domains are added and sizes vary from 600 million to 1.4 billion records.

```
$ curl -s https://scans.io/data/rapid7/sonar.fdns/20141220_dnsrecords_all.gz | \
  zcat | head -n 10

001706.com,a,198.2.204.106
001706.com,ns,dns1.name-services.com
001706.com,ns,dns2.name-services.com
001706.com,ns,dns3.name-services.com
001706.com,ns,dns4.name-services.com
001706.com,ns,dns5.name-services.com
001706.com,soa,dns1.name-services.com info.name-services.com 2002050701 10800 3600 604800 3600
001707.com,a,23.80.132.68
001707.com,ns,f1g1ns1.dnspod.net
001707.com,ns,f1g1ns2.dnspod.net
```