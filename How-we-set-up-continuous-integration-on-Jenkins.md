1. At https://cloud-images.ubuntu.com/locator/ec2/, pick the latest `hvm:ebs-ssd` instance for the region (`us-east-1` in our case)
    1. Choose the dedicated `CI` VPC, with IAM role `Jenkins-CI`.
    1. Tag it `Environment`: `ci`
    1. Give it the `jenkins-ci` security group (inbound port 443)
    1. Launch it!
1. Name it `Jenkins-CI`
1. Give yourself temporary SSH access (via the security group) and install Jenkins:
    1. `sudo apt-get update && sudo apt-get dist-upgrade`
    1. Follow the instructions at https://pkg.jenkins.io/debian-stable/ to install:
        ```sh
        wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
        sudo apt-add-repository 'deb https://pkg.jenkins.io/debian-stable binary/'
        sudo apt-get update
        sudo apt-get install jenkins
        ```