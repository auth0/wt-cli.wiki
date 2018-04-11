Migrating your webtasks from Node 4 to Node 8
===

If you are reading this, you must have previously used [wt-cli](https://webtask.io/cli) to create some Node 4 webtasks on the [webtask.io](https://webtask.io) platform. **Node 4 reaches end of life on 4/30/2018 and will no longer be supported**. You must migrate your webtasks to use Node 8 using the instructions below. 

If you have any non-migrated webtasks on 5/15/2018, we will automatically migrate them to Node 8. Given the differences in execution environments and NPM modules, some of them may break. Therefore we strongly recommend that you perform the manual migration steps below, which allows you to test and stage your webtasks before taking a dependency on the Node 8 version. 

### How do you know a webtask needs to be migrated?

Ensure you are using wt-cli@9.2 or later. 

You can issue `wt ls` command to see the list of all your Node 4 webtasks. You can issue the `wt ls --node8` command to see the list of webtasks that had already been migrated to Node 8. 

You will also see a warning when trying to edit a Node 4 webtask with `wt edit`. 

### Migrate a Webtask

Ensure you are using wt-cli@9.2 or later. 

Use `wt edit {your_webtask} --node8` to start the migration process. The command will make a copy of your Node 4 webtask in the Node 8 environment if it is executed for the first time. You can then edit and test your Node 8 webtask in the Webtask Editor. Independently, you can continue editing your Node 4 version of the webtask with `wt edit {your_webtask}`, until you perform the profile migration (see next section). 

**NOTE** Once created, the Node8 webtask is completely independent from the Node 4 webtask, and has a distinct URL. Once you are satisfied with your Node 8 webtask, you need to switch to using the new Node 8 webtask URL in any client application invoking it.

### Migrate wt-cli profile

Ensure you are using wt-cli@9.2 or later. 

Migrating individual webtasks to Node 8 does not immediately affect your wt-cli profile. Any `wt` commands except the ones noted above continue to manage webtasks executing in Node 4. Also, when you run `wt init` on another computer and use the same credentials to log in, you will manage webtasks executing in Node 4. 

Once you have ported all relevant webtasks from Node 4 to Node 8, you can *permanently* update your wt-cli profile to use Node 8. To do this, run `wt init --node8`, and use the same credentials you used originally when setting up wt-cli. After the initialization is complete, all default `wt` commands will manage your Node 8 webtasks. 

### wt-cli migration synopsis

`wt edit {webtask_name} --node8` 

Edits a Node 8 copy of a webtask. When the command is run for the first time, it creates a copy of the Node 4 webtask in a Node 8 environment.

`wt init --node8`

Permanently switches the wt-cli profile from Node 4 to Node 8. **NOTE** you must use the same credentials to authenticate as were used during the original setup.

`wt edit {webtask_name}`

If ran before profile migration with `wt init --node8`, edits the Node 4 webtask. After profile migration, edits the Node 8 webtask. 

### Support

If you have any questions, you can find us on [webtask-chat.slack.com](https://webtask-chat.slack.com) (you can [join here](https://skynet.run.webtask.io/webtask-signup)). Or you can file an issue in this repository. 



