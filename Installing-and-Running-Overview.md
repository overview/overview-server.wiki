# Installing on Windows 8

...working on it...

# Installing on Ubuntu Linux

**Warning** *We support Overview on Ubuntu Linux 14.04 LTS and above. (Really, we support any distribution that includes Postgresql 9.3 or above.) Older versions of Postgresql might not work perfectly.*

First, download the latest release of `overview-server-YYYYMMDDRR.zip` from https://github.com/overview/overview-server/releases. Done? Now you have two ways to install it.

## On the command-line

Just run this:

    sudo apt-get install openjdk-7-jre-headless postgresql
    unzip /path/to/overview-server-YYYYMMDDRR.zip
    cd overview-server-YYYYMMDDRR
    ./run

Leave that running, browse to [http://localhost:9000](http://localhost:9000) and log in as `admin@overviewproject.org` with password `admin@overviewproject.org`.

To quit, press `Ctrl+C` where `./run` is running. Don't worry: your data is safe no matter when you quit.

## Without the command-line

1. Using Ubuntu Software Center, install `openjdk-7-jre-headless` and `postgresql`.
1. Move `overview-server-YYYYMMDDRR.zip` somewhere where you know you can find it again.
1. Right-click on `overview-server-YYYYMMDDRR.zip` and click `Extract here`.
1. Double-click on the new `overview-server-YYYYMMDDRR` folder.
1. Wait for the colorful text to stop scrolling in the terminal that pops up.
1. Browse to [http://localhost:9000](http://localhost:9000) and log in as `admin@overviewproject.org` with password `admin@overviewproject.org`.

To quit, close the terminal. Don't worry: your data is safe no matter when you quit.

# Upgrading (on all operating systems)

Want to download a new version? Download it from https://github.com/overview/overview-server/releases and then:

1. Quit the old version of Overview.
1. Extract the new version (probably near where you extracted the old version).
1. Copy the `database` folder from the _first_ `overview-YYYYMMDDRR` folder into the _second_ `overview-YYYYMMDDRR` folder.
1. Copy the `data` subfolder of the `search-index` folder from the _first_ `overview-YYYYMMDDRR` folder into the _second_ `overview-YYYYMMDDRR` folder's `search-index` subfolder. (Got that? You're copying `overview-server-1111111111/search-index/data` so it becomes `overview-server-2222222222/search-index/data`.)
1. Run the new version of Overview.