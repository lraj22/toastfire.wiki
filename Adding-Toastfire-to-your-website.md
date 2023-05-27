## Via CDN (recommended)

You can import any of the files through the jsDelivr CDN. Include the following lines of code in your HTML page to import the distribution files.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/lraj22/toastfire@c67aeca07217b998a361c74d587cdcc2aeeb759e/dist/toastfire.min.css" integrity="sha256-CSVFBIwGqIKHWxZ1hWDCJ7sEGaI14m44Kh1FbbCfER0=" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/gh/lraj22/toastfire@c67aeca07217b998a361c74d587cdcc2aeeb759e/dist/toastfire.min.js" integrity="sha256-cF5ohXsTdi3cnxrpL8eWXRGE9LiJRKFQpwBgqotXULk=" crossorigin="anonymous"></script>
```

## Via GitHub Releases

You can visit the [releases page](https://github.com/lraj22/toastfire/releases) and download the distribution files from the latest release. This is currently preferred over downloading directly from the repo because every release version is tested and semantically versioned.

Note: The library is **still in development**, so there are no releases yet. If you need to use Toastfire, even though it is in development, try the direct method below.

## Via the repository itself

You can download the latest files directly from [the repository page](https://github.com/lraj22/toastfire). Although these files should work, they may not have been tested thoroughly. Unless you require something specific from the latest files, use one of the other methods.

The distribution files are located in the [dist directory](https://github.com/lraj22/toastfire/tree/main/dist), while the source files are in the [src directory](https://github.com/lraj22/toastfire/tree/main/src). Production sites should generally use distribution files. If you'd like to make your own changes to any files before using them, download the source files.