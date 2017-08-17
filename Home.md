# **NOC-SLACK-ALERTS**

## Introduction to Noc-Slack-Alerts

Slack is a real-time messaging and communication tool. It surely reduces the need for email and acts as a real-time collaboration platform. The channels are super flexible and allow for public or private communication strings focused on project specific or role specific chat. We have maintained specific channels in slack for specific alerts. Alerts will be notified in corresponding channels.

## Slack Channels

We have maintained specific channels in slack for specific alerts. These alerts will be notified in their corresponding channels when they are triggered. The different channels are as follows:

* [Noc-Alerts](#noc-alerts)
    * [Actions to be taken for long running downloader process](#actions-to-be-taken-for-long-running-downloader-process)
* [Appengine-Monitoring](#appengine-monitoring)
    * [Steps for Handling and Escalating GAE Alerts](#steps-for-handling-and-escalating-gae-alerts)
* [Git-Config-Errors](#git-config-errors)
    * [Debugging Git pull failed alerts](#debugging-git-pull-failed-alerts)
   

## Noc-Alerts

The alerts triggering in channel are for long running downloader process. We have to analyse these process and have to check whether the processes are running or not to avoid unnecessary resource usage of the server.

### Actions to be taken for long running downloader process

1. Login to the server. For example: 35.185.107.165

2. Search for the downloader process mentioned in the alert and get its process ID. For example: nodejs-downloader-6
```
abhinkp@nodejs-dl-ml-east1b-8:~$ ps aux | grep nodejs-downloader-6
1137      3878  0.0  0.0  17668  1472 ?        S    Aug14   0:00 /bin/bash /home/akamaidownloader/bin/run-downloader nodejs-downloader-6
abhinkp  12156  0.0  0.0   7844   880 pts/0    S+   07:33   0:00 grep nodejs-downloader-6
abhinkp@nodejs-dl-ml-east1b-8:~$
```

3. Search for child processes.
```
abhinkp@nodejs-dl-ml-east1b-8:~$ pgrep -P 3878 | xargs pgrep -P | xargs pgrep -P 
31249
abhinkp@nodejs-dl-ml-east1b-8:~$
```

4. From the child process, we will get the details of the file corresponding to the downloader process.
```
abhinkp@nodejs-dl-ml-east1b-8:~$ ps aux | grep 31249
abhinkp  16542  0.0  0.0   7840   876 pts/0    S+   07:37   0:00 grep 31249
1137     31249  1.6  0.0 130204  3616 ?        R    Aug15   9:31 /usr/local/akamaidownloader/dvrDownloader/dvrDownloader -s http://livestream-f.akamaihd.net/469832_7502318_lsity7kwf9oono0101g_1_4628@398325 -u Livestream HDNet Downloader -v -f /var/spool/ls-downloader/tmp/nodejs-akamai-downloader/469832_7502318_lsity7kwf9oono0101g_1_4628@398325.akamaidownloader.3883.tmp.flv
abhinkp@nodejs-dl-ml-east1b-8:~$
```

5. Once we get the file, compare the file updating time and server time to ensure whether file is updating or not. Also check the file size and ensure whether the file size is increasing or not. 

6. If file updating time is long before and the file size is not changing/updating. We can ensure that it has been processed and we can kill the processes. Otherwise, do not kill the process.

7. We can also check the file and process status using `stat` and `strace` command respectively.
```
abhinkp@nodejs-dl-ml-east1b-8:~$ stat /var/spool/ls-downloader/tmp/nodejs-akamai-downloader/469832_7502318_lsity7kwf9oono0101g_1_4628@398325.akamaidownloader.3883.tmp.flv
  File: `/var/spool/ls-downloader/tmp/nodejs-akamai-downloader/469832_7502318_lsity7kwf9oono0101g_1_4628@398325.akamaidownloader.3883.tmp.flv'
  Size: 90804772701     Blocks: 177353128  IO Block: 4096   regular file
Device: 810h/2064d      Inode: 39          Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1137/akamaidownloader)   Gid: ( 1137/akamaidownloader)
Access: 2017-08-15 22:01:42.856976628 -0400
Modify: 2017-08-16 07:40:03.103711300 -0400
Change: 2017-08-16 07:40:03.103711300 -0400
 Birth: -
abhinkp@nodejs-dl-ml-east1b-8:~$
```

```
sudo strace -p 31249
```

8. If you are using `strace`, do check the output of the command. If the output is showing as if it is writing/processing, do not kill the process. If it is showing timeout, kill it.

9. In you are using `stat`, from the output please check whether the file is updating/processing. If it is updating, do not kill the process. Otherwise, kill it.


## Appengine-Monitoring

The alerts triggering in this channel are from Google AppEngine Application. Here, we can find the alerts for Producer-tools-dev's apps like PublicAPI, Leadcapture, Donations & Xcast. 

### Steps for Handling and Escalating GAE Alerts

1. Click on the link mentioned in the alert. This will take you to the Stackdriver Interface or you can directly access the [Stackdriver Interface](https://app.google.stackdriver.com/services/app-engine?project=analytics-production) 

2. Check for the service in the left column "Logging" for which you get the Alert and click on that. For Eg. X-cast. 

3. This will take you to the Logging Page. Change the log level to "Error" from the drop-down menu and analyse the logs.

4. Check for the end points that are taking more than 2s and inform the same to Producer-Tools team.

5. If the alerts are not resolving within 10-15 mins, escalate to Producer-Tools team.


## Git-Config-Errors

In this channel we will get the alerts whenever the server fails to pull from Git.

### Debugging Git pull failed alerts

1. Login to the server mentioned in the Alert. For example: `nodejs-dl-ml-east1b-6.gc.lsops.org`. You can get the IP address of this server from [Sensu](https://sensu.lsops.org/#/clients)

2. Check puppet log in the server `/var/log/ls-cloud-instance-configure.log`
```
2017-08-17 08:14:35,179 - ls-cloud-instance-configure - ERROR -   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    22  100    22    0     0   4591      0 --:--:-- --:--:-- --:--:-- 11000

2017-08-17 08:14:35,179 - ls-cloud-instance-configure - INFO - Executing - puppet apply --modulepath=/etc/puppet/modules/puppet2-7-23/ -e 'include cloud::masterless::nodejs_downloaders_gc'
2017-08-17 08:14:56,309 - ls-cloud-instance-configure - INFO - notice: Finished catalog run in 13.16 seconds

2017-08-17 08:14:56,309 - ls-cloud-instance-configure - ERROR -   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    22  100    22    0     0   7689      0 --:--:-- --:--:-- --:--:-- 22000

2017-08-17 08:14:56,309 - ls-cloud-instance-configure - INFO - Reporting to sensu with check - nodejs-dl-ml-east1b-6.gc.lsops.org_cloud_puppet_configure : status - 0 -  message - ['Applied class : base_server::cloud::gce::masterless', 'Applied class : cloud::masterless::nodejs_downloaders_gc']
2017-08-17-08:15:01 : Sleeping for 20 seconds before git pull.
```
3. Analyse the logs and see if NOC team can fix it. Or else escalate it to the corresponding team.
