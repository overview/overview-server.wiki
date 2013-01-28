To save costs, we don't keep our staging system online all the time. Instead, we make it reasonable to be able to spin it up through scripts.

But the scripts aren't all written. This is what it takes to set up a staging environment.

## Prerequisites

You'll need the `overview-manage` script on your desktop. It's just a wrapper to `ssh` the `manage` instance.

You'll also need the prerequisites from [[Deploying from scratch to Amazon]], so you can spin the instances up. (TODO: add spin-up functionality to overview-manage?)

## Database

1. `AWS_KEYPAIR_NAME=manage ./create_instance.rb database_staging us-east-1a`
1. `overview-manage add-instance staging.database.10.x.x.x`
1. `overview-manage ssh staging database`
1. On the EC2 Management Console, go to "Snapshots", pick the most recent "Daily backup" and click "Create volume". Make it "Standard" and the same size as the original. (On EC2, it can't be any smaller.) Go to "Volumes", find the new volume (its status will be "Loading...", meaning it can be mounted but will initially be a bit slow), and "Attach" it to the `database-staging` instance under `/dev/sdf`.
1. In the `staging-database` instance: `sudo /etc/init.d/postgresql stop && sudo rm -rf /var/lib/postgresql/* && echo '/dev/xvdf1 /var/lib/postgresql auto defaults 0 0' | sudo tee -a /etc/fstab && sudo mount /var/lib/postgresql && sudo /etc/init.d/postgresql start`