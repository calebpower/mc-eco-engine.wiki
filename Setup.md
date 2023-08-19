# Setup

These steps will guide you through the building and installation of the MC Eco Engine.

## Building the Project

To compile this software, you need the Java 17 LTS JDK. We've tested this primarily
with OpenJDK. We use `gradle` to compile the software and manage dependencies.

If you're on Windows, you should be able to use the `gradlew.bat` wrapper script
to kick off your build.

```sh
gradlew.bat clean shadowJar
```

If you're on FreeBSD, Linux, or another UNIX-like system, you can use the `gradlew`
wrapper script instead.

```sh
./gradlew  clean shadowJar
```

You can pass in other variables and gradle options. For example, if you're on FreeBSD
and you have multiple JDK installations, and perhaps you'd also like to refresh
dependencies, test, and increase verbosity, you can use the following:

```sh
JAVA_VERSION=17 ./gradlew clean test shadowJar --refresh-dependencies --info
```

If completed properly, the JAR artifact should be located at `build/libs/EcoEngine.jar`.

## Executing the Project

You'll always need to tell **EcoEngine** some basic configuration information
so that it can connect to the database and properly authenticate with third-party
vendors. This is done by specifying the path to the configuration file on launch.
If the configuration file does not exist, **EcoEngine** will create a default
configuration file for you and then exit.

**EcoEngine** uses JSON as a basis for its configuration file. We don't believe
that whitespace has any place in code or configuration other than for aesthetic
purposes, so we've tossed out the notion of using something like YAML instead.
Below is a table of the configuration options that you'll want to verify before
launching **EcoEngine**.

A configuration file can be used by appending `--config <config-file-location>`
to the command string on execution. If one does not exist already, it will be created
and the program will gracefully terminate.

| Parameter                  | Type    | Description                                                                          |
|----------------------------|---------|--------------------------------------------------------------------------------------|
| .api                       | object  | API endpoint configuration options.                                                  |
| .api.port                  | integer | The port that will be exposed for access.                                            |
| .api.allowedOrigins        | string  | The CORS allowed origin security setting-- often `*` for testing.                    |
| .api.requireAuth           | boolean | Not currently implemented. Will be used to determine whether auth is enforced.       |
| .db                        | object  | Database configuration options.                                                      |
| .db.endpoint               | string  | The database endpoint, formatted as `host[:port]` -- the port defaults to 3306.      |
| .db.username               | string  | The username associated with the user that will access the database.                 |
| .db.password               | string  | The password associated with the user that will access the database.                 |
| .db.database               | string  | The name of the database that will be used to store the persistent state.            |
| .db.prefix                 | string  | A string to be prepended to all table names.                                         |
| .db.secure                 | boolean | True if and only if the SQL driver should connect to the database securely.          |
| .log                       | object  | Logger configuration options.                                                        |
| .log.debug                 | boolean | True if and only if debug logs should be enabled.                                    |

All of the above configurations may be overridden by command line arguments. For
example, if log debugging is normally disabled but you want it to be enabled for
the duration of the run, you can specify that on the command line. As an example,
consider the following.

```sh
java -jar EcoEngine.jar --config config.json --log.debug true
```

## FreeBSD Installation

If your intent is to run this software on FreeBSD, you can use the following to
make your life just a little bit easier.

### Installation Directories and Artifacts

First, you should have the following directory tree set up.

```
/usr
-> /local
---> /mc-eco-engine
-----> /bin     # binary artifacts to be executed
-----> /config  # configuration files
-----> /src     # source code for easier deployment
```

You'll actually want to initialize `/usr/local/mc-eco-engine/src` with `git`, like so:

```sh
mkdir -p /usr/local/mc-eco-engine
cd /usr/local/mc-eco-engine
git clone https://github.com/calebpower/mc-eco-engine src
```

Then, put the following script at `/usr/local/mc-eco-engine/upgrade.sh`:

```sh
#!/usr/local/bin/bash

###############################################################
#  Copyright (c) Caleb L. Power et. al. All rights reserved.  #
#                -- Modified 2023-07-16 --                    #
###############################################################

BASE_DIR="$(dirname -- "$(readlink -f -- "$0")")"
BINARY="${BASE_DIR}/bin/EcoEngine.jar"
ARTIFACT="${BASE_DIR}/src/build/libs/EcoEngine.jar"

printf '[%s] Checking for updates.\n' "$(date)"

cd src
if [ "$(git pull)" != "Already up to date." ] \
    || [ ! -f "${BINARY}" ] \
    || [ ! -f "${ARTIFACT}" ] \
    || [ "$(sha256sum "${BINARY}" | awk '{print $1}')" \
        != "$(sha256sum "${ARTIFACT}" | awk '{print $1}')" ]; then
  printf '[%s] Compiling newest version.\n' "$(date)"
  ./gradlew clean shadowJar
  printf '[%s] Loading new binary.\n' "$(date)"
  service mc-eco-engine stop
  cp "${ARTIFACT}" "${BINARY}"
  service mc-eco-engine start
  printf '[%s] Mission complete.\n' "$(date)"
else
  printf '[%s] Upgrades unnecessary. Carry on.\n' "$(date)"
fi
```

You can have that run on a cron job or something. You may want to make sure
that whatever service user you're using (below, we're using `ecoenginesvc`)
is properly a sudoer so that they can restart the service, for example in
`/usr/local/etc/sudoers.d/99-ecoengine`:

```sh
%ecoenginesvc ALL= NOPASSWD: /usr/sbin/service mc-eco-engine *
```

### Service Installation

You can use the following rc.d script at `/usr/local/etc/rc.d/mc-eco-engine`:

```sh
#!/bin/sh

## MC Eco Engine

# REQUIRE: SERVERS mysql-server
# KEYWORD: shutdown
#
# Add the following line to /etc/rc.conf to enable camp web site:
# ecoengine_enable (bool): Set to "NO" by default.
#           Set to "YES" to enable the MC Eco Engine.

. /etc/rc.subr

name=ecoengine
rcvar=ecoengine_enable

extra_commands="status"

start_cmd="${name}_start"
stop_cmd="${name}_stop"
describe_cmd="${name}_describe"
status_cmd="${name}_status"

user="ecoenginesvc"
pidfile_daemon="/var/run/${name}_daemon.pid"
pidfile_child="/var/run/${name}_child.pid"
jarfile="/usr/local/mc-eco-engine/bin/EcoEngine.jar"
configfile="/usr/local/mc-eco-engine/config/config.json"
logfile="/var/log/${name}.log"

load_rc_config $name
: ${ecoengine_enable:="NO"}

ecoengine_start() {
  if [ -f $pidfile_child ]; then
    echo "The daemon seems to be running already."
  else
    daemon -u ${user} -P ${pidfile_daemon} -p ${pidfile_child} -o ${logfile} java -Xms4G -Xmx4G -jar ${jarfile} --config ${configfile}
    echo "Successfully started the service."
  fi
}

ecoengine_stop() {
  if [ -f $pidfile_child ]; then
    kill -2 `cat ${pidfile_child}`
    sleep 1

    if [ -f $pidfile_child ]; then
      kill -9 `cat ${pidfile_child}`
      sleep 1

      if [ -f $pidfile_child ]; then
        echo "Could not stop the service."
      else
        echo "Forcibly killed the service."
      fi

    else
      echo "Gracefully stopped the service."
    fi

  else
    echo "The service doesn't seem to be running."
  fi
}

ecoengine_describe() {
  echo "MC Eco Engine"
}

ecoengine_status() {
  if [ -f $pidfile_child ]; then
    echo "The service appears to be running."
  else
    echo "The service does not appear to be running."
  fi
}

run_rc_command "$1"
```

### Service Options

To enable the service, you'll need to add the following line to `/etc/rc.conf`:

```sh
ecoengine_enable="YES"
```

After all of that, you can refer the following for usage:

```sh
service mc-eco-engine { start | stop | restart | status | describe }
```
