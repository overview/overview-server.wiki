You're trying to change Overview's configuration options? Great.

# What you need

You need to know what Overview component you're trying to configure and what option you're trying to set for it.

Configuration options look like this: `-Doverview-server.props.overview.multi_user=false`.

Here's how you can set them.

# When you're using Runner

Did you follow the instructions at [[Installing and Running Overview]]? If so, things are easiest.

## If you use the command-line

Add the configuration option with a `-D` in front to the end of the `./run` command. For instance, `./run -Doverview-server.props.overview.multi_user=false`.

## If you use the Windows shortcut

Instead of double-clicking on the "Overview" icon, do this:

1. Right-click on it and "Copy". Right-click in the folder and "Paste". This will create a backup of the Overview icon; if things go sour, you can always launch Overview with it.
2. Right-click on it and "Edit". That will bring up a text editor.
3. You'll want to change the line that reads, `start runner\runner.bat`. Add the configuration options to the end, so it becomes `start runner\runner.bat -Doverview-server.props.overview.multi_user=false`.
4. Save the file.
5. Double-click on it.

## If you use the Mac OS or Linux shortcut

1. Right-click on the file named `run` and "Copy" it. Right-click in the folder and "Paste". This will create a backup: if things go sour, rename that copy to `run` and your shortcut will work as it did before.
2. Right-click on `run` and "Edit". That will bring up a text editor.
3. You'll want to change the line that reads, `OPTIONS="..."`. Add the configuration options within the quotation marks. For instance, it can become `OPTIONS="-Doverview-server.props.overview.multi_user=false"`. Separate options with spaces, all within the one pair of quotation marks.
4. Save the file.
5. Double-click on the shortcut to run it.

# If you have your own server setup

If you're running Overview's components separately, follow these instructions:

* When we suggest using `-Dworker.jvm.Xmx1400M=`, for instance, you should pass `-Xmx1400M` to the `java` command when you're invoking the worker.

* When we suggest using `-Dworker.props.max_documents=200000`, for instance, then drop the "worker.props" part and add the rest to the `java` command. For instance, in this case you would be calling `java -Dmax_documents=200000 ...`

# Supported options

Overview is rife with undocumented options. Here, we document the ones we strive to support.

| Option | What it does |
| ------ | ------------ |
| `-Dworker.jvm.Xmx3G=` | Allocates 3GB for clustering documents. (The `=` at the end is intentional.) |
| `-Dworker.props.max_documents=200000` | Sets a maximum of 200,000 documents per document set. |
| `-Doverview-server.props.overview.multi_user=true` | Sets "multi-user" mode, which asks users for a username and password. When `false`, you're in "single-user" mode: Overview will simply assume you are an administrator. |

# How does this work?

Overview is built from several separate programs that all run at the same time. When you type `./run`, that starts a program whose sole purpose is to run the other programs.

Here's what the programs are called:

| Name | What it does |
| ---- | ------------ |
| `overview-server` | A web server. (This is what gives web pages to your web browser.) |
| `worker` | Downloads documents from DocumentCloud; parses CSV files; clusters document sets. |
| `documentset-worker` | Processes PDFs; handles searching. |
| `search-index` | Indexes documents so searching is fast. |
| `message-broker` | Helps these separate programs send messages to one another. |
| *`database` | (This one is special, and you can't configure it.) Stores all your data. |

Each of these components (except `database`) is a Java program. So you can set options that Java itself will care about (like `-Xmx`, which says how much memory the program can use), and you can pass properties that Overview will use (`-Doption=value`).