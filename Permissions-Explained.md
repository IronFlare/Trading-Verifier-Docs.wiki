Chrome requires extensions to declare what they intend to do ahead of time in the form of permissions. Based on the permissions each extension asks for, Chrome grants and restricts its access to certain functions in the browser. When an extension requests some [specific broad permissions](https://developer.chrome.com/extensions/permission_warnings#warnings), Chrome will ask the user to confirm those permissions before installing. Below is a complete list of the permissions this extension uses and explanations of what it uses them for.

Not all of these permissions were shown to you when you installed the extension. Chrome only asks you to approve permissions that could potentially be harmful in the wrong hands, like those that modify site data, read your browsing history, or communicate with external devices.

### Read and change your data on all steamcommunity.com sites
This gives the extension access to the contents of profile pages so it can retrieve the user's information and display query results in the sidebar.

### Read and change your data on rlt.glitch.me
This allows the extension to send a request to the gateway server (also called the *request server*) without being subject to [CORS restrictions](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

### Storage
This allows the extension to save the results of queries you've made. If you visit the same profile multiples times in a short period, the extension will retrieve the saved search results instead of repeatedly bothering the server for the same data.

### Alarms
This allows the extension to regularly clear old query results that have been saved. For example, if you visited a profile last Tuesday, the data might have changed since then (i.e., if they were added as a scammer). To avoid displaying incorrect and outdated information, saved results are erased at least once per day, depending on each result's content.

### Notifications
This allows the extension to display a notification with information about updates and changes.