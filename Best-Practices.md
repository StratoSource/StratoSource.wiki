####Best Practices

#####Deploy to a Virtual Machine
The ideal Stratosource implementation is via a VM. Never deploy and run from your workstation.  The recommended configuration is:

> * CPU count: 2
> * Memory: 2g is sufficient, but 4g recommended
 > * 20g (alternately, you can use 10 for initial setup then put your /var/sfrepo folder on a separate virtual drive)

#####Development Setup
In order to run on your workstation for development/testing purposes:
> * run the included dev_setup.py script to install Python dependencies
> * create a database.
> * create a database user.
> * edit ss2/settings.py and provide your database/user/password settings
> * to create the tables and initial data run ./manage.py migrate

Note that for development purposes you should not enable code or config cron jobs.

#####Repo Copy
If you want to work with your repo content consider pushing it to another repo after each snapshot.  In /usr/django there is a **post_cronjob.sh** script where you can add in any custom process after a snapshot has run. This would be a great place to perform a git push of the /var/sfrepo content to another repo and also serves as a backup.
To do this you would add your remote repo to each stratosource repo under /var/sfrepo you want to push.  Then, add a git push command to post_cronjob.sh.

#####Large Configurations
I don't know about you, but our organization has a massive amount of configuration data (labels, email templates, reports, etc).  If you do not need to snapshot a particular type of content avoid doing so in order to keep the downloads smaller.  Consider only using the following types for snapshots, and add others only as you need them:

>* objects
>* fields
>* labels
>* approval processes
>* workflows
>

#####Scheduling
* If managing multiple branches and scheduled downloads be sure to stagger them so that no 2 are running at any given time.  For example, if you have 2 branches, poc and dev, and you enable code downloads be sure to set one at the top of the hour and the other at 15 after the hour.  Code downloads typically run in under 2 minutes but config, depending on which assets are selected, could take as long as 10 minutes.

* Config downloads should be scheduled to run less frequently than code as they change less frequently during a development cycle.  In addition, they are larger and slower.  A good starting point is to schedule code downloads every hour and config every 4, then lower the intervals as needed.

#####Tagging
It is a good idea to frequently add tags to your git repo.  This is one type of activity you can safely do in your stratosource git repo directory. This is useful for easily locating points in time where certain features are implemented, or just prior to a environment refresh.
