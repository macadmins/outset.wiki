## Deploying Outset

Download the [latest release](https://github.com/macadmins/outset/releases), which you push out with a management suite such as Munki or Jamf Pro.

### Caveat

When Outset is installed, the launchd jobs are **automatically invoked**. Any existing scripts already installed into their respective working directories will be run in the expected context. Be sure to test your setup thoroughly before deploying Outset to live systems.

### Rollout

A typical deployment would look like this:

+ install the outset release pkg first, then,
+ install any custom pkg(s) containing your scripts or packages.

 When someone next boots or logs in to the Mac, Outset will process the custom files.