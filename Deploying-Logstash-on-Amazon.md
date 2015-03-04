1. Launch an `m3.medium` with a vanilla Ubuntu 14.04 image. Set hostname `logstash` and security group `logstash`.
2. `overview-manage add-instance logstash/logstash/[10.x.x.x]`
3. `overview-manage ssh logstash logstash` and do the following:

```bash
sudo apt-get update
sudo apt-get -q -y install openjdk-7-jre-headless ruby2.0 ruby2.0-dev build-essential git

# Download/install stuff
wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.4.deb
wget https://download.elasticsearch.org/kibana/kibana/kibana-4.0.0-linux-x64.tar.gz
sudo dpkg -i elasticsearch-1.4.4.deb logstash_1.5.0.beta1-1_all.deb

# Start ElasticSearch (with data on /dev/xvdf)
sudo mkdir -p /var/lib/elasticsearch
sudo chown elasticsearch:elasticsearch /var/lib/elasticsearch
echo '/dev/xvdf /var/lib/elasticsearch auto defaults 0 0' | sudo tee -a /etc/fstab
sudo mount -a
sudo chown elasticsearch:elasticsearch /var/lib/elasticsearch -R
sudo update-rc.d elasticsearch defaults 95 10
sudo /etc/init.d/elasticsearch start

# Start Logstash
# ... set up the configuration files in /etc/logstash ...
git clone https://github.com/elasticsearch/logstash.git
cd logstash
git checkout 1.5
rake2.0 artifact:deb
sudo dpkg -i /home/ubuntu/logstash/rakelib/../build/logstash_1.5.0.rc1.1-1_all.deb
```