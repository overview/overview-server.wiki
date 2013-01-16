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

    AWS_KEYPAIR_NAME=[keyWaiting for new manage instance to start...

Now log in (username ubuntu, and IP address discoverable on the AWS EC2 instances page) and go through the following:

    ssh-keygen # just press Enter when prompted