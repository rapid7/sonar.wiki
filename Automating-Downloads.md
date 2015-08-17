If you plan to use Sonar data, you probably want to keep it up to date, and automatically grab the latest data as it becomes available. The easiest way to accomplish this is through the JSON backend of scans.io:
 https://scans.io/json

This JSON document contains a list of all "studies" (grouped datasets), the path to each data file, and the SHA1 hash of each file. With a little work, you can write a script in your language of choice to parse this file, look for new entries, download the dataset, and verify the SHA1 sum.
