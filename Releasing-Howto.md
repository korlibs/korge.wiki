# Version information

For releasing an official version or Korlibs or Korge we need to change the version string to the specific version.
When pushing that change to the main branch the release will be done automatically and pushed to maven central.
Keep the version numbers below (e.g. `7.0.0-`) aligned with the latest git tag (usually the next official release).

## Korlibs

``` toml
korlibs = "7.0.0-alpha1"
```

Change after releasing an official version the `korlibs` and `korge` releases back to snapshot.

## Korge

The versions in `gradle/libs.version.toml` for the next release looks like the following:

``` toml
korlibs = "7.0.0-alpha1"
korge= "7.0.0-alpha1"
```

Change after releasing an official version the `korlibs` and `korge` releases back to snapshot.

# Releasing

- Change version string in toml files
- First release korlibs, then release korge
- Push a tag with the version to git in either repo --> like: v7.0.0-alpha1
- Change the version string back to snapshot