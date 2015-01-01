Project Sonar produces a [SSL](https://scans.io/study/sonar.ssl) dataset every week. This data is gathered by first performing a TCP SYN scan across the entire IPv4 address space for port 443 and then executing a collection script against every system that returned a positive response. The data is then compared against the previous scan and any new entries (hosts, names, or certificates) are uploaded to scans.io. 

The data consists of three files per week:
 * <date>_certs.gz
 * <date>_hosts.gz
 * <data>_names.gz

All three files are provided as gzip-compressed CSV.

The certs file contains a SHA1 hash of the X509 certificate followed by the base64-encoded X509 certificate itself. The hosts file contains an IP address and the SHA1 hash of the certificate that was found on this system. If multiple certificates are found on a host, these certificate hashes will be displayed in the order they were seen. It is common for a SSL/TLS server to provide multiple certificates in the response, typically consisting of the server's certificate, followed by a certificate authority's glue certificate, and finally the root certificate. The names file contains a SHA1 hash of the certificate followed by the Common Name of one of the SubjectAltName. It is common for a single certificate to have many names associated with it.

Due to the incremental nature of published data, it is necessary to process all historical data files in order to obtain information about the latest scan.