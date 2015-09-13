#Building from source#
1.Prerequisites:
  * [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 1.5+
  * [Maven](http://maven.apache.org/) 2.2.0 +

2.clone the universAAL platform repository:

```
git clone https://github.com/universAAL/platform
```

3.initialise and update submodules:

```
cd platform
git submodule update --init
```

4.go to uAAL.pom and install:

```
cd platform/uAAL.pom
mvn install
```
###Tips###
If you wish to build a stable version, then do this after step 2:
```
git checkout <version>
```

If you wan to use the SSH access then do this instead of step 2:
```
git clone git@github.com:universAAL/platform.git
git merge remotes/origin/ssh_access
```
(if you also wish to build a stable version do the version checkout before the merging)