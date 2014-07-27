## Compatibility
If you are cross-using ScrapBook X with ScrapBook Plus or ScrapBook, or are moving data between these versions, please pay attention to this section, to prevent unexpected problems.

"Old revisions" below means ScrapBook Plus (1.9.24.40b3) and ScrapBook (1.5.9). This section is talking about the compatibility of the latest version (ScrapBook X 1.12.0a17) with them.

### Preferences
ScrapBook X has moved the preferences to extensions.scrapbook.\*, and do not use them in common with the old revisions. To find the previous settings, type "aboug:config" in the address bar, and you can copy the values of scrapbook.\* to the corresponding extensions.scrapbook.\* manually.

### Data file changes
Generally speaking, data of new revision can be browsed normally in the old revisions, and vise versa. But they may not be manipulated or edited normally. Known incompatibilities are as below:
- A sticky note that is not saved in the old revision cannot be manipulated normally in the latest ScrapBook X. You have to remove it and recreate a new one.
- Data files with special or non-ASCII chars that are supported by ScrapBook X and not by the old revisions can not be saved correctly in the old revisions.
- Data items with sub folders cannot be deleted or calculated normally.

### Item property changes
Some items are extended in ScrapBook X and are not existed in the old revisions. Known compatible conditions are as below:
- Data in the old revisions can be imported to the new revision. It is suggested that "import as latest ScrapBook X format" be checked when you are switching to the new revision.
- Data in the new revision can be imported to the old revisions, but non supported properties will missing; since Scrapbook X 1.12.0a5, non supported properties will be imported to the datasource, but are still missing on exporting.

### Fulltext cache changes
ScrapBook X has changed the format of fulltext cache, which is incompatible with the old revisions. You have to update the fulltext cache before performing a fulltext search when shifting the revision to make it work normally.