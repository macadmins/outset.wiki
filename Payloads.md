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
                        <data>
                        BASE64_ENCODED_DATA
                        </data>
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

Because payloads are delivered by MDM and are immutable, script hashing is not performed and [`hash verification`](https://github.com/macadmins/outset/wiki/Security#file-verification-optional) is not required.



## Generating payloads with `outset-payload`

Outset 4.2.0 includes a helper script `/usr/local/outset/Outset.app/Contents/Resources/outset-payload` that can be used to generate payload plists ready for uploading to your MDM.

outset-payload can operate on individual files or a prepared folder structure

### Generate from one or more files

Run outset-payload on one or more files using the following syntax:

```bash
outset-payload --file /path/to/file1.sh [--file /path/to/file2.sh] --target <type>
```

 - `--file` can be specified multiple times.
 - `<type>` specifies one of the outset processing types. Default is `login-once`  

### Generate from a directory

To create an empty directory structure run:

```bash
outset-payload --create-payload-dirs <dirname>
```

where `<dirname>` is the path to a root directory structure. If this path doesn't existing it will be created. This will populate the named directory with the standard outset processing folders.

With a folder structure populated with your desired script payloads run:

```bash
outset-payload --directory <dirname>
```

### Additional Options

The following additional options are recommended:

 - `--identifier <name>`: Sets a unique payload identifier (required if deploying more than one payload in seperate plists)
  - `--output <filename>`: Outputs the results to the named file. Default is `outset-payload.plist` in the current directory.

Run with `--help` to see all available options.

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
			<data>
                        ZWNobyAnSGVsbG8sIFdvcmxkISc=
                        </data>
		</dict>
		<key>boot-once</key>
		<dict>
			<key>Boot once Script</key>
			<data>
                        ZWNobyAnSGVsbG8sIFdvcmxkISc=
                        </data>
		</dict>
		<key>login-every</key>
		<dict>
			<key>Login every Script</key>
			<data>
                        ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBldmVyeSAxIFNjcmlwdCcK
                        </data>
		</dict>
		<key>login-once</key>
		<dict>
			<key>Login once Script</key>
			<data>
                        ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBldmVyeSAxIFNjcmlwdCcK
                        </data>
		</dict>
	</dict>
	<key>script_payloads_special</key>
	<dict>
		<key>login-every</key>
		<dict>
			<key>Special login every Script</key>
			<data>
                        ZWNobyAnSGVsbG8gZnJvbSBsb2dpbiBldmVyeSAxIFNjcmlwdCcK
                        </data>
		</dict>
	</dict>
</dict>
</plist>
```
