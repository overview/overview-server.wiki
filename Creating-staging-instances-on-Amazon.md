To save costs, we don't keep our staging system online all the time. Instead, we make it reasonable to be able to spin it up through scripts.

This ought to be a one-liner, but it isn't quite.

## Prerequisites

You'll need the `overview-manage` script on your desktop, described at the bottom of [[Deploying from scratch to Amazon]]. It's just a wrapper to `ssh` the `manage` instance.

You'll need the `manage` instance set up, and a `logstash` instance, too. The IP address of the `logstash` instance should be in `aws-overview-tools/scripts/user-data/*.txt`. (The only reason it wouldn't be is if we restarted logstash for some reason.)

We create staging using snapshots of our production database and search index. That means you need recent backups named `[database] Daily backup` and `[searchindex] Daily backup`.

## Code

1. Check out the `aws-overview-tools` repository and `cd` into it.
2. Run `./scripts/staging-start.sh`. (This takes ~30 minutes, mostly waiting for some stupid database queries. You can probably continue with the rest of these instructions after a mere 10 minutes.)
3. [Edit DEPLOY_HACK](https://github.com/overview/aws-overview-config/edit/master/DEPLOY_HACK) in `aws-overview-config` and commit it. This ensures that we'll regenerate config files with the new staging IP addresses.
4. Run `overview-manage deploy aws-overview-config staging`
5. Run `overview-manage deploy overview-server@master staging`

And test away, at http://staging.overviewproject.org

## Differences between `staging` and `production`

* The `staging` database has a different password.
* The cookie domain is different. We don't have any cookies on `overviewproject.org`: we only have them on `www.overviewproject.org` and `staging.overviewproject.org`. That ensures no overlaps.
* Only on `production` do we redirect from `http(?:s)://overviewproject.org` to `https://www.overviewproject.org`.

## Similarities between `staging` and `production`

* The network topology is the same
* The configuration files are near-identical. The only differences are specified in `/opt/overview/config/manage/config.yml` and `secrets.yml` on the `manage` instance.
* The `staging` database is a snapshot of the `production` one.
* The SSL key is the same.

## Security concerns

* Our users' sensitive data is on the `database-staging` instance, so if that database is hacked, we expose real data. Our only comfort is that the hacker can't edit the live database (it's on a different computer, with a different password, in a different security group).

Shut down the `staging` instance when it isn't in use.

## Shutting down

Run `script/staging-stop.sh`.

This will terminate all staging instances and associated volumes.