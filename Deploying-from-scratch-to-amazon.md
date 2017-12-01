## These instructions are deprecated as of 2015, used for legacy installations only. Please install using [overview-local](https://github.com/overview/overview-local).

## Prerequisites
This guide is only for those who are happy with the command-line. It won't include full paths, so you'll need to navigate on your own.

* The [aws command-line tools](http://aws.amazon.com/cli/)
* Ruby, with `gem install bundler`

## Amazon Web Services (AWS) Authentication

Do this before starting, on your development computer.

* Create an SSH keypair (you have one of these already, right?)
* Upload your SSH keypair, so you can log on to EC2 instances:
  * Visit [Keypair management](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:) and click _Import Key Pair_.
  * Choose your SSH public key file and enter a helpful name, like `adamhooper`. This is your "keypair name".
  * Click _Import_.
* Create a new Access Key, so you can spin up and shut down EC2 instances and such:
  * Visit the [User management](https://console.aws.amazon.com/iam/home#s=Users) page, select your user id, and select action _Manage Access Keys_
  * Select _Create Access Key_ and download or copy the Secret Key.
  * Create `~/.aws/aws-overview-credentials.sh` and add content like this:
```
export AWS_ACCESS_KEY_ID=[access key id]
export AWS_SECRET_ACCESS_KEY=[secret key]
export AWS_KEYPAIR_NAME=[keypair name]
export AWS_DEFAULT_REGION=us-east-1
export OVERVIEW_MANAGE_HOST=ubuntu@[some IP we don't publish here]
```
  * Run `source ~/.aws/aws-overview-credentials.sh`.

You need to run `source ~/.aws/aws-overview-credentials.sh` every time you want to run Overview management tools. Consider using wrapper scripts or adding it to your `.bashrc`.

# VPC

Treat the `overview` VPC as living documentation. A redux:

1. Create a VPC `overview`, CIDR `10.0.0.0/16`.
2. Create a subnet `overview`, VPC `overview`, in our availability zone, with CIDR block `10.0.0.0/24`, auto-assign public IP.
3. Create an internet gateway `overview`, attach it to VPC `overview`, and add a route to it for `0.0.0.0/24` on the `overview` default route table.
4. Add all the appropriate IDs to `aws-overview-tools/script/launch-overview-environment.sh`
5. Create a second subnet, `overview2`, in a different availability zone. (The load balancer won't initialize without two availability zones.)

# Security groups

Treat the `production-web`, `production-worker` and `production-database` security groups as living documentation. Ditto `production-conglomerate`, which is for when you put all of those services on the same machine.

Also create a `production-load-balancer` security group: it accepts ports 80 and 443.

# Machine roles

Treat the `production-conglomerate`, `production-worker`, `production-database` IAM roles as living documentation.

# Elastic IP address

Create an Elastic IP address, unassociated, and point the authoritative DNS A record `www.overviewdocs.com` to it.

# Secrets on S3

Treat the `overview-production-secrets` S3 bucket as living documentation.

# Load balancer

1. Create an EC2 "Target group" called `production-frontend`. Set it to port `9000`.
2. Create an EC2 "Application Load Balancer" called `production-load-balancer`. Add listeners for ports 80 and 443. Choose the `overview` VPC and the `overview` and `overview2` subnets.
3. When prompted, "Request a new certificate from ACM". Create a certificate for `overviewdocs.com` _and_ `www.overviewdocs.com`. Then choose it where you're creating the load balancer.
4. Choose the `TLS-1-2-2017-01` security policy.
5. Choose the `production-load-balancer` security group
6. Choose the `production-frontend` target group
7. Register the `production-conglomerate` instance with the target group

*The Play web server includes a redirect rule: all requests other than `https://www.overviewdocs.com` will be forwarded to `https://www.overviewdocs.com`. This is configured by the `OV_URL` environment variable.*

# Creating the `manage` instance

The `manage` instance is a critical Amazon EC2 instance ... but the entire system will run fine if it doesn't exist. It's the only SSH endpoint that's open to the outside world. It compiles Overview and logs in to other instances to restart their services.

## Spin up the `manage` instance

First, create the instance. Spin up a `t2.micro` on the `overview` VPC with Ubuntu 15.04 -- choose the `us-east-1 + 64-bit + hvm` AMI from https://cloud-images.ubuntu.com/releases/15.04/release/ (ami-7b6cb610 at time of writing)

Set security group to `manage` (it has just SSH access), and give a `manage` IAM role (which can read/write the `overview-builds` S3 bucket, launch/terminate instances, and create snapshots). Ensure it has a public IP.

There must also be a `build` security group which allows SSH from `manage`.

Run the following:

1. `sudo apt-get update`
1. `sudo apt-get dist-upgrade`
1. `sudo apt-get update`
1. `sudo apt-get install build-essential git ruby2.1 ruby2.1-dev awscli`
1. `sudo gem install bundler`
1. `sudo mkdir -p /opt/overview`
1. `sudo chown ubuntu:ubuntu /opt/overview`
1. `cd /opt/overview && git clone https://github.com/overview/aws-overview-tools.git`
1. `cd aws-overview-tools/manage && bundle install --deployment`
1. `sudo ln -s /opt/overview/aws-overview-tools/manage/run.sh /usr/local/bin/overview-manage`
1. `ssh-keygen` and press Enter when prompted for a password
1. `cat ~/.ssh/id_rsa.pub` and add that as a `manage` keypair in EC2
1. Add the following to the `manage` instance:

```
# https://www.pivotaltracker.com/story/show/101122362
Host 10.0.0.*
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

## Test that the `manage` instance can build

1. `overview-manage build overview-server`. It should complete in 10-15 minutes.

# Creating the `logstash` instance

## Setting up error emails

Logstash will email us when messages bode badly. It'll send errors to [Amazon SNS](https://aws.amazon.com/sns/) and we developers can subscribe from there.

1. On a dev machine, `aws sns create-topic --name LogstashAlarms` and jot down the `TopicArn` that comes back.
2. On a dev machine, `aws sns subscribe --topic-arn [ARN] --protocol email --notification-endpoint [your email]`
3. Click the confirmation link in the email Amazon just sent you
4. In the AWS iAM web interface, create a policy called `PublishLogstashAlarms` with a statement that allows "publish" to `TopicArn`.
5. Attach the `PublishLogstashAlarms` policy to the `Logstash` iAM role.
6. Copy/paste the ARN into `cloud-init/logstash.txt`, in `aws-overview-tools`, where it belongs in the Logstash config file.

## Starting the instance

In `aws-overview-tools`, run `script/launch-logstash.py`. This will create a logstash instance.

Now, back on the `manage` instance, send messages to logstash:

1. `sudo apt-get install rsyslog-relp`
1. `echo '$ModLoad omrelp' | sudo tee /etc/rsyslog.d/39-logstash.conf && echo '*.* :omrelp:LOGSTASH_IP:2514' | sudo tee -a /etc/rsyslog.d/39-logstash.conf`, where `LOGSTASH_IP` is the IP address.
1. `sudo systemctl restart rsyslog`

## Setting up Elastic Load Balancer log messages

Elastic Load Balancer will create lots of log files in an S3 bucket; we want Logstash to read them. We'll get AWS to notify Logstash of new files using SQS, the Simple Queue Service. To set it up:

1. Create an S3 bucket, `overview-production-load-balancer-logs`, by choosing "Create this location for me" when enabling access logs on a load balancer. (There may be a chicken-and-egg problem here; if you haven't created the load balancer, come back to this step later.)
2. On a dev machine, `aws iam create-policy --policy-name OverviewReceiveElbLogs --policy-document '{"Version":"2012-10-17","Statement":[{"Action":["s3:GetObject","s3:ListBucket","s3:DeleteObject"],"Effect":"Allow","Resource":["arn:aws:s3:::overview-production-load-balancer-logs","arn:aws:s3:::overview-production-load-balancer-logs/*"]}]}'`.
3. Attach the new OverviewReceiveElbLogs policy to the "logstash" IAM role.

# Prepare conglomerate

Overview used to have four machines: `worker`, `web`, `database` and `searchindex`; we squished them all together into a single `conglomerate` instance.

Now that the `manage` instance is up and running, we can use it to set up other machines. Do this from your local computer, with your local `overview-manage` script that SSHs in to `OVERVIEW_MANAGE_HOST`.

1. Verify these are set: the `production-*` security groups; the `production-*` IAM roles; the `overview-production-secrets` S3 bucket (with secrets inside it); the `overview-builds` S3 bucket (with `production.zip` inside it).
1. Create two volumes on EC2 and tag them `production-database` and `production-searchindex`. At the time of writing, the database was `500gb gp2` and the searchindex one was `300gb gp2`.
1. Attach each in turn to the `manage` instance, run `mkfs.ext4 /dev/xvdf`, and detach.
1. On your local computer, check out `aws-overview-config`, ensure your AWS environment variables are set, and run `script/launch-conglomerate production`.

### Create the Overview database

Within a few minutes you should be able to `overview-manage ssh production conglomerate` from your dev machine. Do so.

The database directory is empty. We'll create it like this:

1. `sudo -u postgres createuser --no-createdb --no-createrole --no-superuser overview`
1. `sudo -u postgres createdb -O overview overview`

### Back up the `database` and `searchindex` volumes

We need to back up databases.

Our implementation and rationale:

* We just take a snapshot of the entire volume. Rationale: [it works](http://www.postgresql.org/docs/9.4/static/backup-file.html) and [it's replicated over S3](http://aws.amazon.com/ebs/).
* We don't bother automatically replicating to other regions or outside AWS. Rationale: easier/cheaper. We don't need the extra availability (if an availability zone goes down, we can simply suffer) or durability (if EC2 *and* S3 both lose our data, the world won't end).

(If these decisions change, update the wiki.)

1. On the `manage` instance, `crontab -e` and add the following lines, replacing `DATABASE_VOLUME_ID` and `SEARCHINDEX_VOLUME_ID` with the appropriate volume IDs (e.g., `vol-abcd1234`):

    ```
    0 2 * * * aws ec2 create-snapshot --region us-east-1 --volume-id DATABASE_VOLUME_ID --description '[database] Daily backup' > /dev/null
    0 2 * * * aws ec2 create-snapshot --region us-east-1 --volume-id SEARCHINDEX_VOLUME_ID --description '[searchindex] Daily backup' > /dev/null
    0 3 * * * for id in $(aws ec2 describe-snapshots --region us-east-1 --output text | grep 'Daily backup' | cut -f7,8 | sort -k 2 | head -n-14 | cut -f1); do aws ec2 delete-snapshot --region us-east-1 --snapshot-id $id; done
    ```

1. Test by running the scripts once, minus the `>/dev/null`, and then looking at the snapshots in EC2. (Use `sudo su -` before running them, to wipe out any environment variables that might authenticate you.) This first snapshot will be very slow; future snapshots tasks will speedy because they use clever diff algorithms.

You can restore from the snapshot in the EC2 Management Console: just highlight the snapshot and click "Create Volume".

# Set up shortcuts on your development machine

For details on how to use the `overview-manage` command, see [here](https://github.com/overview/aws-overview-tools/tree/master/manage).

You can't SSH directly to the web servers from your development machine, but you can avoid the hassle of remembering IPs.

Create a script on your development machine, `overview-manage` (in your `PATH`--for instance, in `~/bin`), with the following contents:

```bash
#!/bin/sh

. ~/.aws/aws-overview-credentials.sh

if [ "$1" = "ssh" ]; then
  if [ -n "$2" ] && [ -n "$3" ]; then
    IP_ADDRESS_COMMAND="overview-manage status | grep '$2' | grep '$3' | head -n 1 | cut -f 4"
    SSH_COMMAND="ssh \$($IP_ADDRESS_COMMAND)"
    ssh -A -t "$OVERVIEW_MANAGE_HOST" $SSH_COMMAND
  else
  ssh -A -t "$OVERVIEW_MANAGE_HOST" "env AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY AWS_KEYPAIR_NAME=$AWS_KEYPAIR_NAME AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION bash --login"
  fi
elif [ "$1" = "show-logs" ]; then
  IP_ADDRESS=$(overview-manage status 2>/dev/null | grep logstash | head -n1 | cut -f4 | sed 's/\s//g')
  echo "Browse to http://localhost:9292 to browse production _and_ staging server logs"
  set -x
  ssh -NL "9292:$IP_ADDRESS:5601" "$OVERVIEW_MANAGE_HOST"
else
  ssh -A -t "$OVERVIEW_MANAGE_HOST" "env AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY AWS_KEYPAIR_NAME=$AWS_KEYPAIR_NAME AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION /usr/local/bin/overview-manage $@"
fi
```

Now, you don't need to run `ssh` directly any more:

* `overview-manage [COMMAND...]` will SSH in, run `overview-manage` and disconnect. (Try it with, say, `overview-manage status` and `overview-manage deploy production/master`)
* `overview-manage ssh` will SSH to the `manage` instance. (This is useful if there are build problems.)
* `overview-manage ssh production conglomerate` will SSH through the `manage` instance to the first `production/conglomerate` instance. (Use `overview-manage status` to see all instances.)
* `overview-manage show-logs` will let you browse to http://localhost:9292 to see recent logs.

# Create plugins

Our plugins run as Docker containers on Amazon ECS. There are two big parts to it. Unfortunately, they were configured through the GUI and it's hard to remember all the steps involved. It goes something like this:

## 1. Create a "plugins" ECS cluster

I completely forget the details. Definitely needs a VPC and two Availability Zones. I _do_ remember how to add a new instance to the cluster:

1. Start to create an instance with the latest [Amazon ECS AMI Image](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-optimized_AMI_launch_latest.html)
2. Choose `t2.large` or larger.
3. Choose `ecsInstanceRole` role.
4. Add this userData:
    ```
    #!/bin/bash
    echo ECS_CLUSTER=your_cluster_name >> /etc/ecs/ecs.config
    ```
5. Don't add any extra volumes.
6. Set the "plugins" security group, which only allows input on ports `3000-39999` from `plugins-load-balancer`.

The cluster has task definitions (I forget how they came about). The tasks will run and auto-register with the "plugins" load balancer.

## 2. Create a "plugins" EC2 load-balancer

This isn't a success yet, but it may be soon:

1. Add a "target group" per plugin. Basically, that means associating a name to a port number (in the `3000-3999` range). The traffic is all `HTTP` and the health check should be on `/metadata`, because all plugins implement that URL.
2. Add the ECS container instance to each target group. (TODO figure out how to do this automatically.)
3. Create an "Application" load balancer. You'll have to give it a default listener: pick the "overview-heartbeat" plugin. Set the load balancer to "HTTPS" and give it our SSL key, `STAR.overviewdocs.com`.
4. Add a "Listener" per hostname: for instance, `plugin-word-cloud.overviewdocs.com` pointing to the `plugin-word-cloud` target group.
5. Configure DNS entries in Route 53 to point to the load balancer.