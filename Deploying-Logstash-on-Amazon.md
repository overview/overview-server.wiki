1. Launch an `m3.medium` with a vanilla Ubuntu 14.04 image. Set hostname `logstash` and security group `logstash`.
2. `overview-manage add-instance logstash/logstash/[10.x.x.x]`
3. `overview-manage ssh logstash logstash` and do the following:

```bash
sudo apt-get update
sudo apt-get -q -y install openjdk-7-jre-headless ruby2.0 ruby2.0-dev build-essential git haproxy

# Download/install stuff
wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.4.deb
wget https://download.elasticsearch.org/kibana/kibana/kibana-4.0.0-linux-x64.tar.gz
wget https://download.elasticsearch.org/logstash/logstash/packages/debian/logstash_1.4.2-1-2c0f5a1_all.deb
wget https://download.elasticsearch.org/logstash/logstash/packages/debian/logstash-contrib_1.4.2-1-efd53ef_all.deb
sudo dpkg -i elasticsearch-1.4.4.deb logstash_1.5.0.beta1-1_all.deb logstash_1.4.2-1-2c0f5a1_all.deb logstash-contrib_1.4.2-1-efd53ef_all.deb

# Start ElasticSearch (with data on /dev/xvdf)
sudo mkdir -p /var/lib/elasticsearch
sudo chown elasticsearch:elasticsearch /var/lib/elasticsearch
echo '/dev/xvdf /var/lib/elasticsearch auto defaults 0 0' | sudo tee -a /etc/fstab
sudo mount -a
sudo chown elasticsearch:elasticsearch /var/lib/elasticsearch -R
sudo update-rc.d elasticsearch defaults 95 10
sudo /etc/init.d/elasticsearch start

# Start Logstash
git clone https://github.com/elasticsearch/logstash.git
cd logstash
git checkout 1.5
rake2.0 artifact:deb
sudo dpkg -i /home/ubuntu/logstash/rakelib/../build/logstash_1.5.0.rc1.1-1_all.deb
sudo /opt/logstash/bin/plugin install logstash-input-relp
sudo /opt/logstash/bin/plugin install logstash-output-elasticsearch
# ... [not documented here] set up the configuration files in /etc/logstash ...

# Start Kibana
screen # and then...
/home/ubuntu/kibana-4.0.0-linux-x64/bin/kibana
# and then Ctrl+a Ctrl+d

# Start haproxy
echo 'ENABLED=1' | sudo tee -a /etc/default/haproxy
echo -e "frontend kibana\n\tbind 0.0.0.0:80\n\tdefault_backend kibana_backend\n\nbackend kibana_backend\n\tserver kibana localhost:5601" | sudo tee -a /etc/haproxy/haproxy.cfg
```