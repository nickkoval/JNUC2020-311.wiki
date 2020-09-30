# Welcome to the JNUC2020-311 Session Information!

## Application Programmer Interfaces (API)
Jamf has two APIs: the Classic API and the Jamf Pro API. They can be accessed by navigating to https://<yourjamfprourl>/api. It's worth noting that the Jamf Pro API is still in beta currently. Jamf has some great documentation (especially around encoding your API username and password) that you can find here: 
* https://developer.jamf.com

## Applications & Tools for multiple Jamf Pro Servers:
* Jamf Cloud Package Replicator (a.k.a) [jamfcpr](https://github.com/BIG-RAT/jamfcpr)
  * Used to copy packages between two Jamf Pro Servers
* [JamfMigrator](https://github.com/jamf/JamfMigrator)
  * Used to copy groups, policies, profiles and other items between two Jamf Pro Servers

## Custom .plist files and Jamf Pro
Jamf Pro can use custom .plist files in a number of different ways to control settings on macOS. The following Jamf Nation Articles and Technical Papers are a good primer for understanding how to generate .plist files, what to do with them to deploy them to your client computers and how to modify settings if you aren't using a macOS device to manage your macOS devices:
* [Deploying Custom Configuration Profiles using Jamf Pro](https://www.jamf.com/jamf-nation/articles/648/deploying-custom-configuration-profiles-using-jamf-pro)
* [Deploying Managed Bookmarks to Google Chrome using a plist and configuration profiles with custom payloads](https://www.jamf.com/jamf-nation/discussions/25882/deploying-managed-bookmarks-to-google-chrome-using-a-plist-and-configuration-profiles-with-custom-payloads)
* [Managing Setting for Computer Applications using JSON Schema and Jamf Pro](https://www.jamf.com/resources/technical-papers/managing-settings-for-computer-applications-using-json-schema-and-jamf-pro/)

## Understanding `awk`
Awk is its own programming language. Having a basic working knowledge of it will make scripting much easier and more streamlined. A quick guide for awk can be found at:
* https://www.tutorialspoint.com/awk/awk_quick_guide.htm

But `awk` can be much more powerful when you have some knowledge of Regular Expressions. As a primer for REGEX, I recommend reviewing the MacAdmins Campfire Session "Getting Started with REGEX" by William "Bill" Smith [talkingmoose](https://github.com/uliwitness/talkingmoose) here:
* https://www.youtube.com/watch?v=Wc8Kpw0nEww