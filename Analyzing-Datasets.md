Project Sonar datasets are a compromise between file size and ease of analysis. With the exception of the [[SSL|SSL-Certificates]] and [[More SSL|More-SSL-Certificates]] datasets, Sonar data is designed to be processed as concurrent streams on a single medium-spec multi-core server.

The key tenets for Sonar data processing:
 1. File input and output should always be compressed to reduce disk IO.
 2. Every line is a unique record and the order of the dataset is not relevant.
 3. Parallel-friendly utilities should be used whenever possible.
 4. GNU Parallel should be used with non-parallel tools such as DAP.

For tenet #1, consider large datasets such as [[HTTP|HTTP]]. A single file can be 75Gb or more. Decompressing this file is possible, but a waste of space, and there is a good chance that your decompression speed will be faster than the equivalent disk read speed. 

All Sonar data is gzip compressed and we use the ```pigz``` utility to decompress datasets using multiple cores. The output of a processing pipeline should also be piped back into a compression utility whenever possible. In the past we have used the BZ2 algorithm with ```pbzip2```, but the parallel mode of BZ2 is not compatible with many data processing tools (Hadoop, 7z, etc). The gzip format is not particularly efficient, but its widely compatible with the data processing ecosystem. 

The example below demonstrates an efficient way to extract all results for the 1.1.0.0/16 IP range from the 2014-10-20 [[UDP|UDP]] NetBIOS scan. This will use all available hardware threads and complete much faster than using gzip or zcat on its own. 
```
$ pigz -dc 20141020-netbios-137.csv.gz | grep ',1\.1\.' | pigz -c > 20141020-netbios-137_1.1.0.0.csv.gz
```

Tenet #2 means that since the results are not ordered, there is no reason why your own processing has to preserve the record sequence. One case where this is important is when using GNU Parallel. There is no need for the ```-k``` option, which preserves order at the cost of slower processing. One caveat is that you may need use ```grep -v``` to exclude non-record lines such as comments or CSV headers.

For tenet #3, you may be surprised by the number of standard Unix tools that support parallel processing modes. The example below using the standard GNU ```sort``` utility to sort a CSV file by its second field in IPv4 order using 12 cores, 16Gb of RAM, and an SSD for temporary space:

```
$ pigz -dc data01.gz | sort -t , -k 2 -V --parallel=12 -S 16G -T /mnt/ssd/tmp | pigz -c > data01.sorted.gz
```

Finally, for tenet #4, keep in mind that any utilities that do not support parallel processing can be made to do so using GNU parallel. The example below runs 12 copies of ```grep``` to speed up filtering across a large dataset. If the utility has a long start-up time (such as DAP), its best to pass a large value to --block-size (100000000 or so) in order to speed things up. RAM usage will increase as a function of block size and the number of jobs, so keep that in mind when selecting the best parameters for your system.
```
$ pigz -dc data01.gz | parallel --gnu -j 12 --pipe "grep ',1\.1\.'" | pigz -c > data01_1.1.0.0.csv.gz
```



