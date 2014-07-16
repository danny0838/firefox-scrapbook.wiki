## Introduction
**ScrapBook X** is a Firefox addon based on [ScrapBook Plus](https://addons.mozilla.org/en-US/firefox/addon/scrapbook-plus/) and also integrated several features in the latest versions of [ScrapBook](https://addons.mozilla.org/en-US/firefox/addon/scrapbook/).

## Installation
Disable or remove ScrapBook or ScrapBook Plus, and then downloading and install ScrapBook X. You can also download a version package from the <a href="https://github.com/danny0838/firefox-scrapbook">source repository</a>, change the file extension to .xpi, and then drag it into Firefox to install a desired version.

## Features

Bug fixes:
- Fixed an issue that capturing a local file gets a bad title.
- Fixed an issue that frame pages are messed up after capture and that some of them are not captured.
- Fixed several URL detection problems in multiple capture.
- Fixed an issue that re-capture prompts multiples dialogs.
- Fixed an issue that some page data are not captured correctly. For example, "background", "bgcolor", and "text" attributes of body, table, etc elements; and styles values with "content:" or data URI scheme. 
- Fixed issues about the combiner: That the combiner may not combine pages correctly. That some styles are messed up or applied to whole page after combined. That non-link style sheets cause the combiner to freeze. That some files linked by a page get lost after combined.

Capture adjustment:
- Redefined some capture options: "Images" unchecked causes images to link to the original url (instead of removed). "Media" (new) unchecked causes media to link to the original url. "Styles" unchecked does not cause inline styles to be removed. "JavaScript" unchecked causes all javascript-firing attributes to be removed, such as onclick and onkeydown.
- (New) Capture text files as HTML.
- (New) Capture and save page with the original encoding.
- Better supports HTML5 standard elements and minimized the source rewriting of a page.
- No longer capture the current status of form elements, to prevent privacy problems.

Improve the editor:
- Delete and DOMEraser can now delete all ScrapBook additions, including highlights, inline annotation, sticky annotations, attached links, etc.
- Removing a highlight no longer leaves an empty span tag.
- No longer creates an empty span at the end of the previous paragraph or at the start of the next paragraph if no contents are in them.
- Adjusted handling of sticky annotations. They are now draggable only in the edit mode, and are automatically saved on page saving.

Improve the undo function:
- Now all ScrapBook edit actions are undo-able and no longer ask for saving.
- Undos are now infinite, instead of only once.
- Correctly separates the undo action across different tabs.

Improve file name support:
- Non-ASCII chars in the file name can now be preserved. Long file names are truncated to prevent potential issues.

Support subfolders:
- Allow subfolders under each data entry (directory). Correctly calculates size of files in subfolders and no errors on deleting a data with subfolder. (ScrapBook doesn't create subfolders on capturing data, but you can add them manually, to embed web data from other sources)

Others:
- Preferences moved from "scrapbook" to "extensions.scrapbook" to fit Firefox standard protocol.
- Delete confirmation now defaults to select "No".
- All highlights and annotations are added "data-sb-obj" attribute for better scripting or automation.