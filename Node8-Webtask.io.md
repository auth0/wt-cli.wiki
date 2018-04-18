# Migrating your webtasks from Node 4 to Node 8

If you are reading this, you must have previously used [webtask.io](https://webtask.io/) to create some Node 4 webtasks. **Node 4 reaches end of life on 4/30/2018 and will no longer be supported.** You must migrate your webtasks to use Node 8 using the instructions below.

If you have not completed the migration process as described in this document by 5/15/2018, we will automatically migrate all your Node 4 webtasks and CRON jobs to Node 8. Given the differences in execution environments and NPM modules, some of them may break. Therefore we strongly recommend that you perform the manual migration steps below, which allows you to test and stage your webtasks before taking a dependency on the Node 8 version.


### Support

If you encounter warnings during the webtask migration process, you can get more information about common causes and remedies [here](https://github.com/auth0/wt-cli/wiki/Node8-Migration-Warnings).  

If you have any questions, you can find us on [webtask-chat.slack.com](https://webtask-chat.slack.com) (you can [join here](https://skynet.run.webtask.io/webtask-signup)). Or you can file an issue in this repository. 