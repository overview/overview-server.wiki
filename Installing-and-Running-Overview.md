# Installing on Ubuntu Linux

**Warning** *We support Overview on Ubuntu Linux 14.04 LTS and above. (Really, we support any distribution that includes Postgresql 9.3 or above.) Older versions of Postgresql might not work perfectly.*

We have two ways of installing Overview on Ubuntu:

## On the command-line

Download the latest release of `overview-server-YYYYMMDDRR.zip` from https://www.overviewproject.org/releases

Just run this:

    sudo apt-get install openjdk-7-jre-headless postgresql
    sudo mkdir /opt/overview
    cd /opt/overview
    unzip /path/to/overview-server-YYYYMMDDRR.zip
    cd overview-server-YYYYMMDDRR
    ./run

