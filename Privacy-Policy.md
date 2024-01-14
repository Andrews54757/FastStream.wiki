## FastStream does not collect any data of any kind.

### 1. There is no telemetry.
**Tip:** Google and Mozilla may still track what extensions you use if you install from their stores. While the risk of Google/Mozilla leaking harmful data is low, FastStream developers recommends manual installation for maximum privacy and security.

### 2. All persistent data is stored locally.

**Note:** [chrome.storage.local](https://developer.chrome.com/docs/extensions/reference/api/storage#property-local) is used for storing configurations. [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) is used for temporarily storing video fragments on non-chromium browsers only. IndexedDB is also used to store saved playback progress data when enabled in settings. This data is stored with a hashed video identifies (PBKDF2, 600000 iterations with 128 bit salt) [[See Code]](https://github.com/Andrews54757/FastStream/blob/f591fbc62de9115e205ae176db0bf0a832fee30e/chrome/player/modules/SecureMemory.mjs). 

### 3. No servers

**Note:** FastStream will contact servers used for fetching videos or subtitles. FastStream developers do not operate or maintain any of these servers. Manually installed versions of FastStream may also check [Github](https://github.com/Andrews54757/FastStream/blob/main/package.json) for retrieving the latest available version [[See Code]](https://github.com/Andrews54757/FastStream/blob/f591fbc62de9115e205ae176db0bf0a832fee30e/chrome/player/utils/UpdateChecker.mjs).