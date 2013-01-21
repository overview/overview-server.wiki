## Prerequisites

This guide is only for those who are happy with the command-line. It won't include full paths, so you'll need to navigate yourself.

Do this before starting:

* Download the `aws-overview-tools` repository, to use the tools within it.
* Create a `~/.aws/aws-credential-file.txt`, as specified elsewhere on the Internet.
* Create `EC2_PRIVATE_KEY` and `EC2_CERT` files and ensure they're always in your environment--again, as specified elsewhere on the Internet.
* Install ruby 1.9, and then `gem install bundler`
* Install an RSA keypair in Amazon Web Services (this can be your usual SSH identity), and add the private key to your SSH agent (using ssh-add) if it isn't already there. This guide will refer to the keypair name you typed into Amazon as `[keypairname]`.
* Within each `aws-overview-tools` subdirectory, run `bundle install`

## The `manage` instance

The `manage` instance is a critical Amazon EC2 instance ... but the entire system will run fine if it doesn't exist. It's the only SSH endpoint that's open to the outside world. It compiles Overview and all configuration files for all instances (except itself) that differ from Ubuntu's default config files.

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

Log in (username ubuntu, and public DNS address discoverable on the AWS EC2 instances page) and go through the following:

1. Run `ssh-keygen` # just press Enter when prompted
2. Add the new `~/.ssh/id_rsa.pub` as a "Deploy Key" (with name `aws-overview-tools`) to three GitHub projects: `aws-overview-manage`, `aws-overview-tools` and `overview-server`. (The same key will also need to be copied to all other instances' `~/.ssh/authorized_keys` files, later. Never rely on your own private keys on Overview AWS instances, as we don't want to maintain everybody's keys on every server.)
3. 
    