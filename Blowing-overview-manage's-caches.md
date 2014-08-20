(Written for https://www.pivotaltracker.com/n/projects/928628/stories/69190832)

`overview-manage` stores files in a few places.

Let's iterate over them:

## The `build-cache` volume

This stores Ivy and Node caches, so that the build system doesn't need to download the same files over and over again from remote repositories every time you deploy.

To wipe it, just attach the volume on the `manage` instance, `mkfs.ext4` it, and detach it.

## `/opt/overview/manage`

This stores git checkouts and compiled code, so that repeated deploys don't need repeated builds.

We use instance storage. (In case of data loss, it would be faster to rebuild Overview than to revive the data.) So unmount `/dev/xvdb`, `mkfs.ext4` it, and mount it.

## `/opt/overview/*` on other instances

`overview-manage` deploys to other servers. You may want to delete some files from there, too.

But that's a dangerous thing. If the servers are running, they're using the code in there. So shut down the servers first.

Also: config files get deployed throughout the other instances. If you're trying for a truly clean setup, it might be quicker to just spin up a new instance.