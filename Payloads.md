Outset 4.2.0 contains a feature for deploying scripts as MDM payloads. overrides and run-once are recorded as per usual

### Setup

encode your script as a base64 string: `base64 -i /path/to/script.sh -w80`

construct a payload in the following format:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>script_payloads[IDENTIFIER]</key>
        <dict>
                <key>ACTION_TYPE</key>
                <dict>
                        <key>SCRIPT_NAME</key>
                        <string>BASE64_ENCODED_DATA</string>
                </dict>
        </dict>
</dict>
</plist>
```

#### `ACTION_TYPE`
 
 can be one of the standard outset folder names, e.g. `login-every`, `login-once` etc. You can include multiple action types with additional `<key><string>` pairs per action.

#### `SCRIPT_NAME`
 
 Can be any unique string. `Set the users desktop picture` is a valid script name. You can include multiple scripts per action type with additional `<key><string>` pairs per script.

#### `BASE64_ENCODED_DATA`
 
This is your base64 encoded script

#### `IDENTIFIER` (optional)

The parent key by default is `<key>script_payloads</key>`. Outset will look for this key and process the contents. This key must be unique if deploying multiple profiles so to support this you can add an optional identifier. For example:

```xml
<key>script_payloads-VIP_Users</key>
<dict>
  ...
</dict>
```
You can deploy multiple profiles to a single device and Outset will combine them together for processing. 


## Behaviour

By default, Outset will _only_ process managed payload scripts if present (i.e. delivered via MDM). For testing with local profiles in `/Library/Preferences/`, run outset with the `--debug` flag

If a payload for a givin type is present as a payload, scripts located on device in the `/usr/local/outset/` processing folders will be ignored. For instance a `login-every` payload will cause outset to ignore all scripts in `/usr/local/outset/login-every`

To create an override for a payload delivered script run `/usr/local/outset/outset --add-override payload="Script Name"`

e.g.

```bash
/usr/local/outset/outset --add-override payload="Set the users desktop picture"
```

## Example plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>script_payloads</key>
	<dict>
		<key>boot-every</key>
		<dict>
			<key>Boot every Script</key>
			<string>ZWNobyAnSGVsbG8sIFdvcmxkISc=</string>
		</dict>
		<key>boot-once</key>
		<dict>
			<key>Boot once Script</key>
			<string>ZWNobyAnSGVsbG8sIFdvcmxkISc=</string>
		</dict>
		<key>login-every</key>
		<dict>
			<key>Login every Script</key>
			<string>ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBldmVyeSAxIFNjcmlwdCcK</string>
		</dict>
		<key>login-once</key>
		<dict>
			<key>Login once Script</key>
			<string>ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBvbmNlIDEgU2NyaXB0Jwo=</string>
		</dict>
	</dict>
	<key>script_payloads_special</key>
	<dict>
		<key>login-every</key>
		<dict>
			<key>Special login every Script</key>
			<string>ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBldmVyeSAyIFNjcmlwdCcK</string>
		</dict>
	</dict>
</dict>
</plist>
```
