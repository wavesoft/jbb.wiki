JBB run-time and their profiles are available both as a `npm` modules or as a stand-alone libraries.

## Using npm

For both building JBB modules and run-time you will need `jbb` and the profiles that you will use:

```
~$ npm install --save jbb jbb-profile-three
```

## Using CDN

(Not available yet)

## Downloading

JBB Runtime is also available as stand-alone files that you can use in your projects. You will need to download them and then add them in your website:

* [Download the latest release](https://github.com/wavesoft/jbb/releases)
* [Download the appropriate profile](https://github.com/wavesoft/jbb/wiki/List-of-known-profiles)

When loaded, these files will populate the `JBB` namespace. The decoder will be available as `JBB.Decoder` while each profile will be available as `JBB.Profile.name`.
