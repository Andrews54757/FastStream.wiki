Because of recent changed on Google's end, we now need to run special scripts on Youtube.com to get the required tokens; otherwise, FastStream won't be able to retrieve video data.

As a result, FastStream now requires the [`userScripts`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/userScripts) permission for Youtube playback. This permission allows us to run any code on the Youtube page, including those fetched from online servers such as Google. Because this is a dangerous permission, you need to enable it separately in your browser's extension settings.

## For Chrome
Note: if your chrome version is older than V138, you will need to turn on developer mode in the extensions page.

1. Go to `chrome://extensions/` and click "Details" for the FastStream extension
2. Turn on "Allow User Scripts"

<img alt="image" src="https://github.com/user-attachments/assets/6c3a42f4-af55-4a02-acc4-4d20b61cb9b0" />

## For Firefox
FastStream will automatically ask you for permission when you open a Youtube video with it for the first time. You just need to approve it and it will work after you reload the page.