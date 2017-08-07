We run automated tests on as many features as we can.

# Creating a new jenkins-test-slave AMI

Normally, each push to master will make Jenkins spin up a test slave to run automated tests. The image keeps a cached copy of the libraries it used to compile and test Overview when the image was created.

That's normally fine. There are two reasons it might not be:

1. Our library dependencies change. Since Jenkins spins up a new instance each time it runs a test, each new instance needs to download the latest versions of libraries. This slows things down testing incrementally -- after a year or two, a refresh may be in order.
2. When our dependencies (Java, Tesseract, LibreOffice, Node) change, the test slave won't have the software we need. We need to install those new dependencies.

Here's how to create the new AMI:

1. Browse to https://cloud-images.ubuntu.com/locator/ec2/ and spin up a "hvm:ssd" instance. (It'll only be up for an hour or two.) Configure security group `jenkins-test-slave`
2. `ssh -A` into the Jenkins instance, and _from_ there, SSH into your newly-started instance.
3. Copy/paste this script through SSH:
```sh
#!/bin/sh
#
# This *should* be a cloud-init script, but Jenkins' EC2 plugin puts its own
# important variables in user-data, so we can't put a cloud-init script there.
#
# Instead, you'll have to copy/paste this when creating a new AMI.
#
# Steps:
#
# 1. Launch a fairly speedy EC2 instance with Ubuntu 17.04.
# 2. Copy/paste the following commands.
# 3. Create a snapshot, and turn it into an AMI.
export DEBIAN_FRONTEND=noninteractive

curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -


# http://docs.docker.com/engine/installation/ubuntulinux/
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
echo "deb https://apt.dockerproject.org/repo ubuntu-zesty main" | sudo tee /etc/apt/sources.list.d/docker.list

curl https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo 'deb http://dl.google.com/linux/deb/ stable non-free main' | sudo tee /etc/apt/sources.list.d/google.list

sudo apt-get -y -q update
sudo apt-get -y -q dist-upgrade
# Again! The first never seems to finish the job...
sudo apt-get -y -q update
sudo apt-get -y -q dist-upgrade
sudo apt-get -y -q install awscli build-essential ca-certificates ca-certificates-java docker-engine firefox libreoffice openjdk-8-jdk openjdk-8-jre-headless nodejs postgresql-client-9.6 tesseract-ocr tesseract-ocr-ara tesseract-ocr-cat tesseract-ocr-deu tesseract-ocr-fra tesseract-ocr-ita tesseract-ocr-nld tesseract-ocr-por tesseract-ocr-nor tesseract-ocr-ron tesseract-ocr-rus tesseract-ocr-spa tesseract-ocr-swe xvfb unzip zip libyaml-dev python3 python3-dev python3-pip libxss1 libgconf2-4 google-chrome-stable

sudo pip3 install docker-compose
sudo usermod -G docker ubuntu # make "docker start" work for ubuntu

cat <<'EOF' | sudo tee /etc/rc.local
#!/bin/bash
# Set JENKINS_URL and SLAVE_NAME
QS=$(curl "http://169.254.169.254/latest/user-data") # e.g., "JENKINS_URL=xxx&SLAVE_NAME=xxx&..."
saveIFS="$IFS"
IFS="&"
set -- $QS
for assignment in $*; do
  # e.g., "declare JENKINS_URL=xxx"
  declare "$assignment"
done
IFS="$saveIFS"
curl "$JENKINS_URL"jnlpJars/slave.jar -o /tmp/slave.jar && \
  sudo -u ubuntu java -jar /tmp/slave.jar -jnlpUrl "$JENKINS_URL"computer/"$SLAVE_NAME"/slave-agent.jnlp
EOF
sudo chown root:root /etc/rc.local
sudo chmod 755 /etc/rc.local

# Cache Java/Node dependencies.
#
# Do this before creating an AMI. It's unnecessary, and it doesn't cache the
# dependencies of *future* versions of Overview.... Nevertheless, it saves a
# ton of time each build.
git clone https://github.com/overview/overview-server
sudo systemctl start docker # for docker-compose pull

(cd overview-server && ./sbt '; common/update; common/test:update; worker/update; worker/test:update; update; test:update; db-evolution-applier/update' && sudo docker-compose pull && auto/setup-coffee-tests.sh && auto/setup-integration-tests.sh && (cd web && npm install))
rm -rf overview-server
```
4. "Stop" the instance (in AWS website)
5. Create an AMI from the instance, and label it `jenkins-test-slave`
6. Configure the AMI in Jenkins: log in -> configuration -> system -> AMIS -> AMI ID
7. Test the new image by triggering a build in Jenkins. If there's an error, "Start" the instance (in step 4) and iterate, fixing bugs.
8. Terminate the instance.