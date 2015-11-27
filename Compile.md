## Choice A:Compile from maven center
```gradle
compile 'cn.aigestudio.downloader:Downloader:1.4.2'
```

***

## Choice B:Imoprt .aar
Download aar from：[Downloader-1.4.2.aar ](https://bintray.com/artifact/download/aigestudio/maven/cn/aigestudio/downloader/Downloader/1.4.1/Downloader-1.4.1.aar)

***

## Choice C:Import Module
### Step 1
Import moudle Downloader in your project

### Step 2
Add something like below in your settings.gradle file of project:
```gradle
include ':Downloader'
```

Notably, in some version of gradle you need to add module with comma-separated:
```gradle
include ':YourMoudle',':Downloader'
```

click the "sycn now" when it appear on the top-right of IDE window

### Step 3
Add something like below in the dependencies in your build.gradle file of application module:
```gradle
compile project(':Downloader')
```