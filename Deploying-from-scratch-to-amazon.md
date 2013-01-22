## Prerequisites

This guide is only for those who are happy with the command-line. It won't include full paths, so you'll need to navigate on your own.

Do this before starting, on your development computer. You need to, if you want to create AWS instances.

* Download the `aws-overview-tools` repository, to use the tools within it.
* Create a `~/.aws/aws-credential-file.txt`, as specified elsewhere on the Internet.
* Create `EC2_PRIVATE_KEY` and `EC2_CERT` files and ensure they're always in your environment--again, as specified elsewhere on the Internet.
* Install ruby 1.9, and then `gem install bundler`
* Install an RSA keypair in Amazon Web Services (this can be your usual SSH identity), and add the private key to your SSH agent (using ssh-add) if it isn't already there. This guide will refer to the keypair name you typed into Amazon as `[keypairname]`.
* Within each `aws-overview-tools` subdirectory, run `bundle install`

## The `manage` instance

The `manage` instance is a critical Amazon EC2 instance ... but the entire system will run fine if it doesn't exist. It's the only SSH endpoint that's open to the outside world. It compiles Overview and all configuration files for all instances (except itself) that differ from Ubuntu's default config files.

### Creating the `manage` instance

First, create the instance:

    $ AWS_KEYPAIR_NAME=adamhooper ./create_instance.rb manage us-east-1a
    Waiting for new manage instance to start...
    Instance started. Private IP address: 10.10.1.1

    Your next steps:

    1. Log in to the new instance (through the manage instance) to set up its authorized_keys file.
    2. Run overview-manage add-instance ENVIRONMENT.manage.10.10.1.1
    3. Run overview-manage deploy-config ENVIRONMENT [VERSION]
    4. Run overview-manage deploy ENVIRONMENT [VERSION]

The manage instance is a special case, so we can't just follow those steps.

### Adding an `/opt/overview/config` volume to the `manage` instance

Log in (username ubuntu, and public DNS address discoverable on the AWS EC2 instances page) and go through the following:

1. From the EC2 Management Console, create a new Standard, 1GiB EC2 volume. Attach it to /dev/sdf on the `manage` instance. Name it "Overview secrets and configuration" (because that's what it will store).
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

### Adding `aws-overview-tools` to the `manage` instance

The `manage` instance won't be able to spin up instances (because setting up permissions is too much hassle). But it _will_ be able to _manage_ instances. That means it will install Overview software on them and make them restart their services.

That's done with the `aws-overview-tools` repository. Let's add it.

1. `ssh-keygen -f /opt/overview/config/ssh-keys/aws-overview-tools` and press Enter when prompted for a password
1. Copy the contents of `/opt/overview/config/ssh-keys/aws-overview-tools.pub` into the GitHub page, https://github.com/overview/aws-overview-tools/settings/keys (with name `aws-overview-tools`)
1. `echo -e "Host github.com\n  IdentityFile /opt/overview/config/ssh-keys/aws-overview-tools" > ~/.ssh/config`
1. `cd /opt/overview && git clone git@github.com:overview/aws-overview-tools.git`
1. `(cd /opt/overview/aws-overview-tools/manage && sudo gem install bundler && bundle install)`
1. `sudo ln -fs /opt/overview/aws-overview-tools/manage/run.sh /usr/local/bin/overview-manage`

### Adding the other Git repositories to the `manage` instance

The "overview-manage" tool is rearing to go, but we need to fiddle with more SSH keys first.

1. `ssh-keygen -f /opt/overview/config/ssh-keys/overview-server`
1. `ssh-keygen -f /opt/overview/config/ssh-keys/aws-overview-config`

... and add those keys to the appropriate GitHub projects, always named `aws-overview-tools`.

Unfortunately, we can't just put those keys in `~/.ssh/config`: GitHub will accept the first key and deny it access to these two projects. Our solution is to modify the `GIT_SSH` environment variable to choose the correct identity based on project.

Create `~/bin` and add `ssh-with-github-keys`:

    #!/bin/bash

    USER_AND_HOST=$1
    COMMAND=$2

    if [[ $USER_AND_HOST == "git@github.com" ]]; then
      if [[ $COMMAND =~ "aws-overview-config.git" ]]; then
        ssh $1 -i /opt/overview/config/ssh-keys/aws-overview-config $2
      elif [[ $COMMAND =~ "aws-overview-tools.git" ]]; then
        ssh $1 -i /opt/overview/config/ssh-keys/aws-overview-tools $2
      elif [[ $COMMAND =~ "overview-server.git" ]]; then
        ssh $1 -i /opt/overview/config/ssh-keys/overview-server $2
      else
        ssh $1 $2
      fi  
    else
      ssh $1 $2
    fi  

Now:

1. `chmod +x ~/bin/ssh-with-github-keys`
1. `echo "export GIT_SSH=/home/ubuntu/bin/ssh-with-github-keys" >> /home/ubuntu/.profile`
1. Log out and log back in, to pick up the new GIT_SSH variable
1. Test by running `overview-manage checkout` and `overview-manage checkout-config`. The checkouts should appear in `/opt/overview/managed-code/main/repo` and `/opt/overview/managed-code/config/repo`. (These commands would be run automatically in later steps anyway, but they're useful tests.)

### Getting the `manage` instance ready for build

To build our Play project, we need [sbt](http://www.scala-sbt.org/) installed.

1. Copy `sbt-launch.jar` from the Play distribution to `/home/ubuntu/bin`. (We need it from the Play distribution because the most recent version may behave differently.)
1. `echo 'java -jar $(dirname $0)/sbt-launch.jar "$@"' > /home/ubuntu/bin/play`
1. `chmod +x /home/ubuntu/bin/play`

Now the `play` command simply calls `sbt`. That's enough.

### Testing it works

1. `overview-manage build`. It will take a while.