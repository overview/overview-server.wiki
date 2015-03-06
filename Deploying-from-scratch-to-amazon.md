This guide is only for those who are happy with the command-line. It won't include full paths, so you'll need to navigate on your own.

**WARNING** This is obsolete! We have no good way to deploy from scratch. See our staging instructions for a good hint.

What follows is **historical**. It may help you set up the `manage` instance, but it won't get you online.

# Prerequisites

## Basic stuff

* Ask a developer to manually add your public key to the `manage` instance.

## If you'll be developing `overview-manage` or spinning up instances

* Install ruby 2.0+, and then `gem install bundler`
* Download the `aws-overview-tools` repository; within each subdirectory, run `bundle install`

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
```
  * Run `source ~/.aws/aws-overview-credentials.sh`.

You need to run `source ~/.aws/aws-overview-credentials.sh` every time you want to run Overview management tools. Consider using wrapper scripts or adding it to your `.bashrc`.

# Security groups

This is already done; treat what's on AWS as the living documentation.

# Creating the `manage` instance

The `manage` instance is a critical Amazon EC2 instance ... but the entire system will run fine if it doesn't exist. It's the only SSH endpoint that's open to the outside world. It compiles Overview and all configuration files for all instances (except itself) that differ from Ubuntu's default config files.

## Spin up the `manage` instance

First, create the instance:

    $ ./create_instance.rb manage us-east-1a
    Waiting for new manage instance to start...
    Instance started. Private IP address: 10.10.1.1

    Your next steps:

    1. overview-manage add-instance staging/worker/10.10.1.1
    2. overview-manage ssh staging worker to accept its identity
    3. overview-manage deploy aws-overview-config@[CONFIG_VERSION] staging/worker/10.10.1.1
    4. overview-manage deploy overview-server@[CONFIG VERSION] staging/worker/10.10.1.1

The manage instance is a special case. Don't follow those steps. Do the following instead:

## Add the `/opt/overview/config` volume to the `manage` instance

Log in (username ubuntu, and public DNS address discoverable on the AWS EC2 instances page) and go through the following:

1. From the EC2 Management Console, create a new Standard, 1GiB EC2 volume. Attach it to `/dev/sdf` on the `manage` instance. Name it "Overview secrets and configuration" (because that's what it will store).
1. `sudo mkdir -p /opt/overview/config`
1. `sudo chown ubuntu:ubuntu /opt/overview -R`
1. `sudo parted /dev/xvdf mklabel gpt`
1. `sudo parted /dev/xvdf 'mkpart primary ext4 1 -1'`
1. `sudo mkfs.ext4 /dev/xvdf1`
1. `echo '/dev/xvdf1 /opt/overview/config auto defaults 0 0' | sudo tee -a /etc/fstab`
1. `sudo mount /opt/overview/config`
1. `sudo chown ubuntu:ubuntu /opt/overview/config`
1. `mkdir /opt/overview/config/ssh-keys /opt/overview/config/manage`

Now we have a place to store files. It will persist even if the instance shuts down. We will store all keys and passwords here, plus other configuration.

## Put compiled code on instance storage

The `overview-manage` tool generates lots of source artifacts and component artifacts. They can take up a lot of disk space, and they're all cached. Let's write them to instance storage, because there's so much of it.

1. `sudo mkdir /opt/overview/manage`
1. `sudo chown ubuntu:ubuntu /opt/overview/manage`
1. `sudo umount /mnt`
1. `sudo sed -i -e 's/mnt/opt\/overview\/manage/' /etc/fstab`
1. `sudo mount /opt/overview/manage`
1. `sudo chown ubuntu:ubuntu /opt/overview/manage`

## Add `aws-overview-tools` to the `manage` instance

The `manage` instance will install Overview software on the other instances and make them restart their services. It can also spin up build instances.

That's done with the `aws-overview-tools` repository. Let's add it.

1. `ssh-keygen -f /opt/overview/config/ssh-keys/aws-overview-tools` and press Enter when prompted for a password
1. Copy the contents of `/opt/overview/config/ssh-keys/aws-overview-tools.pub` into the GitHub page, https://github.com/overview/aws-overview-tools/settings/keys (with name `aws-overview-tools`)
1. `echo -e "Host github.com\n  IdentityFile /opt/overview/config/ssh-keys/aws-overview-tools" > ~/.ssh/config`
1. `cd /opt/overview && git clone git@github.com:overview/aws-overview-tools.git`
1. `(cd /opt/overview/aws-overview-tools/manage && sudo gem install bundler && bundle install)`
1. `echo '---' > /opt/overview/config/manage/state.yml && ln -sf /opt/overview/config/manage/state.yml /opt/overview/aws-overview-tools/manage/state.yml`
1. `sudo ln -fs /opt/overview/aws-overview-tools/manage/run.sh /usr/local/bin/overview-manage`

## Set up the `manage` secrets and configuration files

The `manage` tool relies on a couple of configuration files to build configuration files for other servers. Let's set those up.

1. `cp /opt/overview/managed-code/config/repo/config/secrets-sample.yml /opt/overview/config/manage/secrets.yml`
1. `cp /opt/overview/managed-code/config/repo/config/config-sample.yml /opt/overview/config/manage/config.yml`

Now edit these files.

These files contain all information that we can't store in our git repositories. Many of these configuration settings involve interactions between processes: our `database` URL, for instance, or the port Netty listens on for HTTP traffic.

## Test that the `manage` instance can build

1. `overview-manage build overview-server`. It should complete in 10-15 minutes.
1. `overview-manage build aws-overview-config`. It should be much faster.

# Prepare other machines

Now that the `manage` instance is up and running, we can use it to set up other machines.

The other machines will all be behind a firewall: HTTP and HTTPS can pass, and everything else stops. (This is because the instances all have their own Security Groups, as configured from the AWS Management Console.) The instances will only allow SSH access from the `manage` instance (and each other). So we need a key for that.

On the `manage` instance, run `ssh-keygen`. Import the contents of `/home/ubuntu/.ssh/id_rsa.pub` to the AWS Management Console, as the "manage" keypair.

Do not copy the private key to your development machine. There's no point (because the instances it allows access to are all firewalled), and attackers who can't hack the `manage` instance might be able to hack your machine instead for the same effect.

## The `database` instance

The database is another complex component because it needs a special volume for holding data.

__This component is the most likely to change as we measure performance__

### Create the `database` instance

Create the instance from your development machine, using the `manage` key:

    $ AWS_KEYPAIR_NAME=manage ./create_instance.rb database us-east-1a
    Waiting for new database instance to start...
    Instance started. Private IP address: 10.10.1.2

    Your next steps:

    1. overview-manage add-instance staging/worker/10.10.1.2
    2. overview-manage ssh staging worker to accept its identity
    3. overview-manage deploy-config staging.worker.10.10.1.2 [CONFIG_VERSION]
    4. overview-manage deploy staging.worker.10.10.1.2 [OVERVIEW_VERSION]

Now log into the database instance from the `manage` instance, using the IP provided. (This gets you through the one-time prompt to check the host's authenticity.)

Notice that Postgres is already running on this instance, because it was installed as part of the AWS image.

### Store data on another volume

We want _all_ Postgres data to be stored on a separate volume which survives after the instance terminates. We shouldn't use `CREATE TABLESPACE`, because we want Postgres' own system tables to be on the volume. So instead, we'll create a volume for `/var/lib/postgresql`.

1. Run `sudo /etc/init.d/postgresql stop`
1. From the EC2 Management Console, create a new Standard, 300GiB EC2 volume. Attach it to `/dev/sdf` on the `database` instance. Name it "Overview database".
1. `sudo parted /dev/xvdf mklabel gpt`
1. `sudo parted /dev/xvdf 'mkpart primary ext4 1 -1'`
1. `sudo mkfs.ext4 /dev/xvdf1`
1. `echo '/dev/xvdf1 /var/lib/postgresql auto defaults 0 0' | sudo tee -a /etc/fstab`
1. `sudo mv /var/lib/postgresql/9.1 /home/ubuntu/9.1`
1. `sudo mount /var/lib/postgresql`
1. `sudo chown postgres:postgres /var/lib/postgresql`
1. `sudo mv /home/ubuntu/9.1 /var/lib/postgresql/9.1`
1. `sudo /etc/init.d/postgresql start`

### Create the Overview database on the `database` instance

Let's create the actual database for Overview. (Woo-hoo!)

1. On the `database` instance: `sudo -u postgres createuser --no-createdb --no-createrole --no-superuser --pwprompt overview`
1. On the `database` instance: `sudo -u postgres createdb -O overview overview`
1. On the `manage` instance: edit `/opt/overview/config/manage/config.yml` and set up the IP address, username and password for the `database` instance. (Use the password you just typed in here.)

TODO: let's create separate roles for evolutions, worker, and web. (Right now, the web server executes the evolutions, which is a Play-imposed problem. Once we solve that, we'll have more to gain.)

### Set up the `database` instance for managing

1. Run `overview-manage add-instance production/database/10.10.1.2` to tell the `manage` instance about the new `database` instance.
1. Run `overview-manage deploy aws-overview-config production/database/10.10.1.2` to finish configuring the new database.
1. Log in to the database instance and run `sudo /etc/init.d/postgresql stop; sleep 2; sudo /etc/init.d/postgresql start`. (`overview-manage` does not restart Postgres automatically, because it's very rarely needed. It only reloads the configuration files. We need to restart Postgres when changing a few configuration parameters, such as the IP addresses the server listens on.)

### Back up the `database` instance

We need to back up databases.

Our implementation and rationale:

* We just take a snapshot of the entire volume. Rationale: [it works](http://www.postgresql.org/docs/9.1/static/backup-file.html) and [it's replicated over S3](http://aws.amazon.com/ebs/).
* We don't bother automatically replicating to other regions or outside AWS. Rationale: easier/cheaper. We don't need the extra availability (if an availability zone goes down, we can simply suffer) or durability (if EC2 *and* S3 both lose our data, the world won't end).
* We don't freeze the filesystem when backing up. Rationale: Postgres is consistent up to the most recent `fsync`, and since `fsync=on`, the most recent `fsync` is recent indeed. Our backups are exactly what we'd get if the plug were pulled on a physical disk during normal operation: a quick filesystem repair is all we need. (The web is awash with `ec2-consistent-snapshot` references, but we don't use it: it requires a database lock, which doesn't scale.)

(If these decisions change, update the wiki.)

1. On the IAM Management Console, Create User with name `manage` and an access key but no password.
1. Still in the IAM Management Console, select the new user, go to "Attach User Policy", and use the "Policy Generator" to allow only "Amazon EC2 -> CreateSnapshot".
1. Copy the contents of the access key file into `/home/ubuntu/.aws/env.sh` on the `manage` instance, chmod `0700`, with the format `#!/bin/sh\nAWS_ACCESS_KEY="[key]" AWS_SECRET_KEY="[key]" "$@"`.
1. Download EC2 API tools, at least version 1.6: `wget http://mirrors.us.kernel.org/ubuntu//pool/multiverse/e/ec2-api-tools/ec2-api-tools_1.6.1.1-0ubuntu1_all.deb`
1. `sudo dpkg -i ec2-api-tools*.deb` on the `manage` instance
1. On the `manage` instance, `crontab -e` and add the following line: `0 2 * * * /home/ubuntu/.aws/env.sh /usr/bin/ec2-create-snapshot VOLUME_ID --description "Daily backup"`, where `VOLUME_ID` looks like `vol-abcd1234`
1. Test by running `/home/ubuntu/.aws/env.sh /usr/bin/ec2-create-snapshot VOLUME_ID --description "Daily backup"`. (This first snapshot will be very slow; future snapshots tasks will speedy because they use clever diff algorithms.)

You can restore from the snapshot in the EC2 Management Console: just highlight the snapshot and click "Create Volume".

## The `worker` instance

Each worker has a single Java program running, managed by an upstart script.

Start one like this:

1. `AWS_KEYPAIR_NAME=manage ./create_instance.rb worker us-east-1a`
1. Run `overview-manage add-instance production/worker/10.x.x.x`
1. ssh through the `manage` instance to the new one
1. `overview-manage deploy aws-overview-config production/worker/10.x.x.x` (it may fail because the code isn't deployed)
1. `overview-manage deploy overview-server production/worker/10.x.x.x`

The worker will likely crash, because there's no database schema yet. We'll restart it later.

## The `web` instance

At long last! The `web` instance runs both haproxy (for SSL) and a Netty server.

Start one like this:

1. `AWS_KEYPAIR_NAME=manage ./create_instance.rb web us-east-1a`
1. Run `overview-manage add-instance production/web/10.x.x.x`
1. ssh through the `manage` instance to the new one
1. Run `overview-manage deploy aws-overview-config production/web/10.x.x.x` (it may fail because the code isn't deployed)
1. Run `overview-manage deploy overview-server production/web/10.x.x.x`

### The `web` instance's public IP address

We want a permanent IP address, since it takes too long for an edited DNS record to propagate. The IP address should forward traffic to our `web` instance.

1. Create an "Elastic IP address" in Amazon EC2
1. Associate the address with the `web` instance
1. Use the Elastic IP address in DNS

# Set up shortcuts on your development machine

You can't SSH directly to the web servers from your development machine, but you can avoid the hassle of remembering IPs.

Create a script on your development machine, `overview-manage` (in your `PATH`--for instance, in `~/bin`), with the following contents:

```bash
#!/bin/sh

. ~/.aws/aws-overview-credentials.sh
MANAGE_SERVER="ubuntu@the-manage-instance-public-DNS-address.amazonaws.com"

if [ "$1" = "ssh" ]; then
  if [ -n "$2" ] && [ -n "$3" ]; then
    IP_ADDRESS_COMMAND="overview-manage status | grep '$2' | grep '$3' | head -n 1 | cut -f 4"
    SSH_COMMAND="ssh \$($IP_ADDRESS_COMMAND)"
    ssh -t "$MANAGE_SERVER" $SSH_COMMAND
  else
    ssh -t "$MANAGE_SERVER" "env AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY bash --login"
  fi
elif [ "$1" = "show-logs" ]; then
  IP_ADDRESS=$(overview-manage status 2>/dev/null | grep logstash | head -n1 | cut -f4 | sed 's/\s//g')
  echo "Browse to http://localhost:9292 to browse production _and_ staging server logs"
  set -x
  ssh -NL "9292:$IP_ADDRESS:80" "$MANAGE_SERVER"
else
  ssh -t "$MANAGE_SERVER" "env AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY bash --login /usr/local/bin/overview-manage $@"
fi
```

Now, you don't need to run `ssh` directly any more:

* `overview-manage [COMMAND...]` will SSH in, run `overview-manage` and disconnect. (Try it with, say, `overview-manage status` and `overview-manage deploy production/master`)
* `overview-manage ssh` will SSH to the `manage` instance. (This is useful if there are build problems.)
* `overview-manage ssh production web` will SSH through the `manage` instance to the first `production/web` instance. (Use `overview-manage status` to see all instances.)

### TODO: Setting up Logstash on the `logstash` instance

(Don't do this quite yet: we haven't gotten Logstash installed....)

Logstash will store all logs from all computers: both from staging and production.

1. `wget -O - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -`
1. `sudo apt-add-repository 'deb http://packages.elasticsearch.org/logstash/1.4/debian stable main'`
1. `sudo apt-add-repository 'deb http://packages.elasticsearch.org/elasticsearch/1.0/debian stable main'`
1. `sudo apt-get update` (If you run into https://logstash.jira.com/browse/LOGSTASH-2150, delete the `deb-src` lines from `/etc/apt/sources.list`) 
1. `sudo apt-get install logstash elasticsearch`