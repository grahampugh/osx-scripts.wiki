* Mount the DMG and copy the contents of the silent installer DMG into a new folder:
```
    $ mkdir /tmp/SPSSStatistics
    $ cp -r /Volumes/SPSSStatistics/* /tmp/SPSSStatistics/
```
* Edit `installer.properties`. If using a site-wide Authorisation code (available in Mac VT KeePass), unhash `site=1`. If using the license server, unhash `license=1` and set `LSHOST`:
```
    LSHOST=my.spss.licenseserver.example.com
```
* Create a company name:
```
    COMPANYNAME=My Company
```
* Save `installer.properties` and repackage the DMG:
```
    $ hdiutil create -volname "SPSS v22 Silent Installer" -srcfolder /tmp/SPSSStatistics -ov ~/SPSS_22.dmg
```
* You can find out the installer_item_size at this point, for entering into the plist:
```
    $ cd /tmp/SPSSStatistics/
    $ du -k
```
* Mount the Munki repo if you haven't already, and copy the DMG into the appropriate area, ensuring it is executable:
```
    $ cp ~/SPSS_22.dmg /Volumes/munki_repo/pkgs/apps/
    $ chmod +x /Volumes/munki_repo/pkgs/apps/SPSS_22.dmg
```
* Create the pkginfo file `SPSS_22.plist` at `/path/to/munki_repo/pkgsinfo/apps/`:
```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
        <key>autoremove</key>
        <false/>
        <key>catalogs</key>
        <array>
            <string>testing</string>
        </array>
        <key>category</key>
        <string>Scientific</string>
        <key>description</key>
        <string>Comprehensive statistical data analysis software.</string>
        <key>developer</key>
        <string>IBM</string>
        <key>display_name</key>
        <string>SPSS 22</string>
        <key>installer_item_location</key>
        <string>apps/SPSS_22.dmg</string>
        <key>installer_item_size</key>
        <string>703004</string>
        <key>installed_size</key>
        <string>842936</string>
        <key>installer_type</key>
        <string>copy_from_dmg</string>
        <key>installs</key>
        <array>
            <dict>
                <key>CFBundleIdentifier</key>
                <string>com.ibm.SPSS.Statistics.22.0.0.0</string>
                <key>CFBundleName</key>
                <string>SPSS Statistics</string>
                <key>CFBundleShortVersionString</key>
                <string>22.0.0.0</string>
                <key>CFBundleVersion</key>
                <string>22.0.0.0</string>
                <key>path</key>
                <string>/Applications/IBM/SPSS/Statistics/22/SPSSStatistics.app</string>
                <key>type</key>
                <string>application</string>
                <key>version_comparison_key</key>
                <string>CFBundleShortVersionString</string>
            </dict>
            <dict>
                <key>path</key>
                <string>/Applications/IBM/SPSS/Statistics/22</string>
                <key>type</key>
                <string>file</string>
            </dict>
        </array>
        <key>items_to_copy</key>
        <array>
            <dict>
                <key>destination_path</key>
                <string>/tmp</string>
                <key>group</key>
                <string>admin</string>
                <key>mode</key>
                <string>go-w</string>
                <key>source_item</key>
                <string>SPSS_Statistics_Installer.bin</string>
                <key>user</key>
                <string>root</string>
            </dict>
            <dict>
                <key>destination_path</key>
                <string>/tmp</string>
                <key>group</key>
                <string>admin</string>
                <key>mode</key>
                <string>go-w</string>
                <key>source_item</key>
                <string>installer.properties</string>
                <key>user</key>
                <string>root</string>
            </dict>
        </array>
        <key>postinstall_script</key>
        <string>#!/bin/sh
    #USER_INSTALL_DIR="/Applications/IBM/SPSS/Statistics/22/"
    /bin/chmod +x /tmp/SPSS_Statistics_Installer.bin
    #tell Java to run silently
    JAVA_OPTS=&quot;$JAVA_OPTS -Djava.awt.headless=true&quot;
    export JAVA_OPTS
    # Now we can install SPSS silently.
    /tmp/SPSS_Statistics_Installer.bin -f /tmp/installer.properties
    # Clean up
    /bin/rm -f /tmp/SPSS_Statistics_Installer.bin /tmp/installer.properties
    exit 0</string>
        <key>minimum_os_version</key>
        <string>10.8.5</string>
        <key>name</key>
        <string>SPSS22</string>
        <key>uninstall_method</key>
        <string>uninstall_script</string>
        <key>uninstall_script</key>
        <string>#!/bin/sh
    rm -rf /Applications/IBM/SPSS/Statistics/22
    # look for other SPSS versions
    if ! [ "$(find /Applications/IBM/SPSS/Statistics/* -depth -type d)" ] &gt; /dev/null 2&gt;&amp;1; then
        rm -rf /Applications/IBM/SPSS
        rm -f /Library/Preferences/.com.zerog.registry.xml
        rm -f /Library/Preferences/com.ibm.spss.plist
        rm -f /private/var/root/Library/Preferences/com.ibm.spss.plist
        rm -rf /Library/Application\ Support/IBM/SPSS
    fi
    # look for other IBM Apps
    if ! [ "$(find /Applications/IBM/* -depth -type d)" ] &gt; /dev/null 2&gt;&amp;1; then
         rm -rf /Applications/IBM
    fi
    exit 0</string>
        <key>uninstallable</key>
        <true/>
        <key>version</key>
        <string>22.0.0.0</string>
        <key>requires</key>
        <array>
            <string>JavaForOSX</string>
        </array>
    </dict>
    </plist>
```
* Ideally this would have an `installer_item_hash key` for integrity. You can cheat and use an existing installation for that.
* Don't forget to makecatalogs:
```
    $ makecatalogs
```
* It should now be safe to remove the cruft you created:
```
    $ rm -rf /tmp/SPSSStatistics ~/SPSS_22.dmg
```
* For completeness, to reduce the risk of attempting to install on a full disk, find out the `installed_size` on a Mac with SPSS installed, for entering into the plist:
```
    $ cd /Applications/IBM/SPSS/Statistics/22
    $ du -k
```