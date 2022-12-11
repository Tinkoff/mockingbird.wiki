Here's a small guide about how to build & run mockingbird locally.

### Prerequisites

To run mockingbird in any variant on your personal machine, you'll need a running mongodb instance.

### Running mockignbird on JVM

Follow the following steps:
1. Install JDK 17. JDK vendor doesn't matter, you can use your preferred distribution. Note that if you choose to run on GraalVM or Liberica NIK, you'll need to install `js` module via `gu` to get scripting feature work properly.
2. Download frontend artifacts from one of the latest [workflow runs](https://github.com/Tinkoff/mockingbird/actions)
3. Create `/dist/out` directory in `frontend` directory and unpack artifact archive into it
4. Create `local.conf` file in `/mockingbird/src/main/resources` (this path is already git-ignored). Here is a minimal example of configuration file:

```
include classpath("application.conf")

ru.tinkoff.tcb {
  db {
    mongo {
        uri = "mongodb://localhost:27017/localdb" <- URI of you mongodb instance/cluster
    }
  }

  security {
    secret = "..."
  }
}
```

5. Run `sbt "project mockingbird-api; run"`