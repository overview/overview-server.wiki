Want to share Overview with the world? Here's how.

It only works on Mac OS and Linux. The resulting binary can run on Windows though. (**FIXME** make it run on Windows. All we need is `run.bat`.)

(Warning: this will take a while.)

1. [[Set up a development environment|Setting up a development environment]]
1. Run `auto/clean-fully.sh`. (This wipes `sbt`'s slate clean.)
1. Run `./build overview-server-0.0.YYYYMMDDNN.zip`, where `YYYYMMDD` is the date and `NN` is `01` if this is the first release of that day, `02` if the second, and so on.
1. Unzip that folder somewhere else. Enter the folder and type `xvfb-run ./run -Doverview-server.props.overview.multi_user=true --sh /home/me/src/overview-server/travis/wait-and-test-integration.sh`, where `/home/me/src/overview-server` is the path to your development folder. If you don't have `xvfb-run` installed, omit it from the command; Firefox will pop up on top of everything while the tests run.
1. Browse to https://github.com/overview/overview-server/releases/new and enter `release/0.0.YYYYMMDDNN` on the commit in question. Upload `overview-server-0.0.YYYYMMDDNN.zip` and enter some notes. (See https://github.com/overview/overview-server/releases/latest for a template.)
1. Write to the `overview-users` mailing list.