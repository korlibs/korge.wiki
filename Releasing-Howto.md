# Version information

## Korlibs

The verion in `gradle/libs.version.toml` stays always on the latest snapshot release, e.g.

``` toml
korlibs = "7.0.0-SNAPSHOT"
```

Keep the version number aligned with the latest git tag (next official/draft release).

## Korge

The versions in `gradle/libs.version.toml` for the next release looks like the following:

``` toml
korlibs = "7.0.0-alpha1"
korge= "7.0.0-SNAPSHOT"
```

Change after releasing an official version the `korlibs` release back to snapshot.

# Releasing

- Push a tag with the version to git --> like: v7.0.0-alpha1
- First release korlibs
- Then release korge
