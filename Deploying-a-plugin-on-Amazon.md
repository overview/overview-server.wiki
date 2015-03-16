We deploy each plugin to its own EC2 instance, to keep them all separate. (This means most plugin servers are idle most of the time. We can consider saving money with Docker.)

# Provision an instance

We'll pretend you're authoring a new plugin, called [overview-word-cloud](https://github.com/overview/overview-word-cloud). (Make believe here. Yes, this plugin already exists and is deployed. If it existed and _wasn't_ deployed, this is what you'd do.)

1. Acquire an SSL key for `wordcloud.plugins.overviewproject.org`
1. Add a `plugin-wordcloud` security group to EC2 in the `plugins` VPC. It should allow `SSH`, `HTTP` and `HTTPS` access to the world.
1. Add a `plugin-wordcloud` _subnet_ to the `plugins` VPC, using other plugins' subnets as templates.
1. Write `script/provision-ec2.sh` for your plugin. It should install packages and document itself. Use https://github.com/overview/overview-word-cloud/blob/master/script/provision-ec2.sh as a template.
1. Follow the instructions in provision-ec2.sh to provision a new `t2.micro` (or larger) instance in the `plugin-wordcloud` subnet. Use your own SSH key.
1. Assign an elastic IP to the new instance, and add a `wordcloud.plugins.overviewproject.org` DNS entry that points to that Elastic IP. At this point you should be able to run `ssh ubuntu@wordcloud.plugins.overviewproject.org` to log in.
1. Run the `provision-ec2` script (or copy-paste all its contents) within that SSH session. This creates a `pm2` user.
1. Add `ecosystem.json` to the plugin, using https://github.com/overview/overview-word-cloud/blob/master/ecosystem.json as a template.
1. Write `/etc/haproxy/ssl-cert.pem` to the instance, with the appropriate permissions. Run `/etc/init.d/haproxy start` and make sure you can `curl -XGET https://wordcloud.plugins.overviewproject.org/metadata -v`. That will SSL is working as expected.
1. Commit and push.
1. Follow the instructions at the bottom of `provision-ec2.sh` to add additional deployers and deploy.

# Deploy a newer version

Any user whose key has been added (see `provision-ec2` for instructions) can run `pm2 deploy production` from a checkout of the plugin source code.

# Check which version is running

`ssh pm2@wordcloud.plugins.overviewproject.org pm2 info www` will give you the current revision (and other info).

# View logs

`ssh pm2@wordcloud.plugins.overviewproject.org pm2 logs` will show you a few recent log entries and stream new log entries to you.