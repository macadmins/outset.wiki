## Deploying Outset

Download the [latest release](https://github.com/macadmins/outset/releases), which you push out with a management suite such as Munki or Jamf Pro.

### Rollout

A typical deployment would look like this:

+ install the [outset release pkg](https://github.com/macadmins/outset/releases)
+ install any [custom pkg(s) containing your scripts](https://github.com/macadmins/outset/wiki/Customize) or packages to the [outset processing folders](https://github.com/macadmins/outset/wiki/FAQ#process).

 When the Mac next boots or a user logs in, Outset will process the custom files from the appropriate processing folder.

## Outset 4.0+

### Login Items Management

It's recommended that Outset be deployed with an associated configuration profile to enforce outset and inform the user that this service is managed by your organisation.

Deploy a [Managed Login Items MDM payload](https://support.apple.com/en-au/guide/deployment/dep07b92494/web) with the following rule:

```xml
<key>Rules</key>
<array>
    <dict>
        <key>RuleType</key>
        <string>LabelPrefix</string>
        <key>RuleValue</key>
        <string>io.macadmins.Outset</string>
        <key>TeamIdentifier</key>
        <string>T4SK8ZXCXG</string>
    </dict>
</array>
```


### Known Issues and Behaviour

 - When Outset is installed, the launchd jobs are **automatically invoked**. Any existing scripts already installed into their respective working directories will be run in the expected context. Be sure to test your setup thoroughly before deploying Outset to live systems.

 - on macOS 13+ If deploying via MDM pre-stage (enrolment), the launch agents may not appear in System Settings -> General -> Login items correctly as a single entry or with the outset icon

   ![Image 4-4-23 at 9 17 AM](https://github.com/macadmins/outset/assets/3598965/176f2559-4975-4e7e-9dad-56f5375964ab)

   This should not affect Outset's behaviour. Once enrolment is complete, re-installing Outset should resolve the issue.

   _The outset 4.0.1 install PKG mitigates against this behaviour by installing launchd plists instead of using SMAppService_ 


