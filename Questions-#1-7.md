1.  What Server Monitoring Software are you using it and where did you get it? 

For our Server Monitoring Software we decided to use Nagios(Core Only). We found the installation process in this link, which was pretty straight-forward to follow and configure.  https://www.linuxtechi.com/install-nagios-core-rhel-8-centos-8/

2.  Provide the build and configuration instructions for your clients and your Network Management Server Software such that another SYS265 student can duplicate your installation.  A good way to test this is to jointly build the environment in one students vSphere area and test the documentation on the other students VMs.

...

3.  Provide a screenshot of your monitored hosts (a dashboard would do it).  You should monitor at least the following.  Server 2019 Server (mgmt01 or ad01), and a Linux Server.  Monitoring fw01 would be a nice touch but is not required.

...

4.  Develop a test that shows an alert when one of your hosts go down (test on linux and windows)

nagstamon

5.  Develop a test that shows an alert when one of your monitored assets hard drives passes a threshold (linux or windows).

https://discuss.newrelic.com/t/relic-solution-setting-up-disk-alerts-in-infrastructure/53268

6.  Lastly, what are the pros and cons of this software, would you recommend it?

...

7.  Be prepared to give a functional demo of your solution (you should do a dry run).