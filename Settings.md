In this window you are able to make changes to the way AMV Tracker functions, as well as to manage your library and tag data. Each tab in Settings is explored in detail here. You can access AMV Tracker's settings by clicking on this button:

![Settings](https://github.com/bsobotka/amv_tracker/blob/main/md_images/icon-md-settings.png)

Below we will explore each tab within the Settings module in turn.

# Data import

![Data import](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-data-import.png)

* **Find yt-dlp.exe**: yt-dlp is an external program that AMV Tracker utilizes to download YouTube videos from the [video entry](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#single-video-entry) screen. Please follow the instructions in the Settings window, or read details [here](https://github.com/bsobotka/amv_tracker?tab=readme-ov-file#installation) or [here](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#downloading-videos-from-youtube) for further information.

* **Find ffmpeg.exe / Find ffprobe.exe**: ffmpeg is an external program that AMV Tracker utilizes to (a) generate thumbnails from locally-stored video files, and (b) mux downloaded audio and video streams in tandem with yt-dlp, mentioned above. Please follow the instructions in the Settings window, or read details [here](https://github.com/bsobotka/amv_tracker?tab=readme-ov-file#installation) or [here](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#downloading-videos-from-youtube) for further information.

* **Fetch amv.org data**: This will run through every video entered in AMV Tracker and, for those with AMV.org video profile URLs provided, will fetch all video data from those URLs. This function is most useful if you are [importing](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#import-from-previous-version-of-amv-tracker) a database from a v1 version of AMV Tracker and had entered video profile URLs in that database, and you want to fetch additional data that may not have been available to record in AMV Tracker v1.

* **DL thumbs from YouTube**: This will run through every video entered in AMV Tracker and, for those with YouTube video URLs, will download the thumbnails for those videos.

* **Generate thumbs from files**: This will run through every video entered in AMV Tracker and, for those with local file paths specified, will generate random thumbnails from those video files. NOTE: You will need ffmpeg.exe and ffprobe.exe in your AMV Tracker base directory (see further details under the [install instructions](https://github.com/bsobotka/amv_tracker#installation)). Please also note that this function can take a long time if processing through many videos.

# Video entry

![Data import](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-video-entry.png)

**NOTE: If you make any changes on this tab, please make sure to press the "Save" button before exiting out of the Settings window.**

## Data checking
* **Data checking**: AMV Tracker can perform "checks" on manual video entries to ensure that certain fields are populated and you are not forgetting to enter data, so that your video entries remain clean and consistently populated. The fields listed here are the ones that can be subject to these inspections-- check the boxes that you would like to include. PLEASE NOTE: Tag fields will be grayed out if there are no tags defined within those tag groups. Please see the [Tag management](https://github.com/bsobotka/amv_tracker/wiki/Settings#tag-management) section below for details on how to add tags to a tag group.

* **'Checks enabled' default setting**: On the [Submission rules](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#submission-rules) tab on manual video entry, there is a checkbox which, if checked, will initiate the data checks described above. With this option you can define its default setting on each new video entry.

## Video entry automation
* **Link pseudonyms to existing entries**: If checked, AMV Tracker will automatically check for any other entries by the provided editor username -- if it finds any, it will automatically populate your new entry with all provided pseudonyms from the existing entries (if there are any). Similarly, if you provide a new pseudonym in an entry, AMV Tracker will update existing entries with the new pseudonym.

* **Auto-populate song genre**: If checked, AMV Tracker will auto-populate the song genre field if the provided artist name has been used in at least one previous database entry, and the song genre field was populated. If multiple genres have been assigned to this artist in previous entries, AMV Tracker will select the one that occurs the most frequently.

* **Auto-generate thumbnails**: If checked (and you have identified the ffmpeg.exe and ffprobe.exe files as shown on the [Data import](https://github.com/bsobotka/amv_tracker/wiki/Settings#data-import) tab), AMV Tracker will automatically generate a thumbnail from a random frame of a video when you provide the local file path to the video file on the [Sources and URLs](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#sources-and-urls) tab in a manual video entry. If you don't like the thumbnail it chooses, you can always click the "Generate thumbnail" button on that screen to find a new one.

* **Default video sources**: Here you can define default [Video Source](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#submission-rules) values for the various data entry points available in AMV Tracker.

* **Default directory for YT downloads**: Here you can select the default folder that will open when you click the "Download from YouTube" button on [manual video entry](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#single-video-entry).

# Search Display

![Search display](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-search-display.png)

This tab allows you to customize how AMV Tracker's main window -- specifically the central portion that displays your video entries -- appears.

* **Search view type**: Determines your [view type](https://github.com/bsobotka/amv_tracker/wiki/Video-list-and-view-types#view-types). Please note that this can also be changed on the main window by clicking either of these two buttons in the center at the top of the window:
![List view](https://github.com/bsobotka/amv_tracker/blob/main/md_images/icon-md-list-view.png) ![Detail view](https://github.com/bsobotka/amv_tracker/blob/main/md_images/icon-md-detail-view.png)

* **Display these fields on search (list view only)**: While in [list view](https://github.com/bsobotka/amv_tracker/wiki/Video-list-and-view-types#list-view), your video entries will be displayed in a spreadsheet-like format. Here is where you can select which columns are displayed -- a list of all available columns (sorted alphabetically) is shown on the left, while the visible columns are shown on the right. Click on a column name in the left section, then click the ">>" button to move it into the visible section. You can alter the order of the columns by clicking the up and down buttons. To remove a column from the right section, click on it and then click the "<<" button.

* **Enable 'Tags - ' prefix on tag column headers**: (Affects List View only.) Checking this box will prepend "Tags - " to any visible tag columns. Can be used to more explicitly identify tag columns in List View.

* **Show duration in min/sec**: (Affects List View only.) If the Duration column is visible in List View and this button is checked, the video duration will be displayed in a min/sec format (for example, 3 min 10 sec). If it is unchecked, it will instead show the duration in seconds (using the previous example, 190). PLEASE NOTE: Due to the way sorting works in the particular PyQt class used to display videos in List View, sorting duration in List View will only work properly if this box is <u>unchecked</u>.

* **Date format**: Select the format you would like date fields to be displayed in throughout AMV Tracker. PLEASE NOTE: Due to the way sorting works in the particular PyQt class used to display videos in List View, sorting by dates in List View will not work properly if the dd/MM/yyyy format is selected.

# Database management

![Search display](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-data-management.png)

This tab is where you will find all functions relating to managing your databases and sub-databases at a high level.

* **Import data from -->**: Click this button to import data from an old version of AMV Tracker. Please see [these instructions](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#import-from-previous-version-of-amv-tracker) for further details. *NOTE: I have plans to allow the user to import data from e.g. a CSV file, however it is not implemented and may or may not be included in future updates. If that functionality is ever added, I will edit this with instructions on how to use that feature.*

* **Export to CSV**: Click this button to select one of your sub-databases from which you would like to export all data.

## Database operations
In AMV Tracker lexicon, a "database" is an [SQLite](https://www.sqlite.org/index.html) file (extension .db) that has been specifically designed to work with AMV Tracker. The database contains all the videos you enter along with all of their data. It also contains every "sub-database" besides the main one, as well as your tag data, [custom tag logic](https://github.com/bsobotka/amv_tracker/wiki/Settings#video-entry-automation), custom lists, and DB-specific settings. It is generally recommended to work within a single database for all of your video entries, and leverage [sub-databases](https://github.com/bsobotka/amv_tracker/wiki/Settings#sub-database-operations) if you wish to keep certain types of entries separate from others; however, you can create new DB files and switch between them here.

* **Create new database**: This will create a new AMV Tracker database with all default settings. Click the button and a window will pop up prompting you to select the directory to save the new file in; after this, you will be prompted to name the file, and then asked if you want to set that new database as the current working database (see next bullet point).

* **Select working database**: Click this button to select a different .db file to set as the current working database (in other words, the database file that AMV Tracker will load and read off of). You can use this function to switch between .db files, if you are working with more than one.

* **Create backup**: Clicking this button will create a backup copy of the current working database. Backups are stored in `Your_AMV_Tracker_directory/db_files/backups`, and are named with the format `current_db_filename__BACKUP_[YYYY_MM_DD].db`, with the date format specifying the day that the backup file was created.

* **Restore backup**: Clicking this button will open a window prompting you to select the backup file you would like to restore. **Restoring a backup file will overwrite your current working database with the backed-up version, and this cannot be undone. Please be careful when using this function.** If you have not created a backup for the current working database, or if you have renamed the file or moved it out of the `AMV Tracker/db_files/backups` directory, AMV Tracker will tell you that there are no backups to restore and no action has been taken. If you have manually moved or renamed the backup file that you wish to restore, you will have to use the "Select working database" function described above, and manually select the file.

* **Delete backups**: Clicking this button will list all of the backup files found in the `AMV Tracker/db_files/backups` directory (regardless of if they are related to the current working database file or not) -- you can select as many as you like to delete.

## Sub-database operations
A sub-database is where your video entries live within the [database](https://github.com/bsobotka/amv_tracker/wiki/Settings#database-operations) file. You can have one sub-DB (called "Main database") or multiple sub-DBs, depending on your wants/needs. It can be useful to create multiple sub-DBs to better organize/categorize your video entries (for example, your main database for AMVs, and a sub-DB for non-anime music videos), but working within a single sub-DB is valid as well. Here you will find all functions related to creating and managing your sub-DBs and the data within them.

* **Add sub-DB**: Click this button to add a new sub-DB to your database file, and to name it.

* **Rename sub-DB**: Click this button to rename any one of your existing sub-DBs. Please note that "Main database" cannot be renamed.

* **Delete sub-DB**: Click this button to delete any of your existing sub-DBs (which will remove all video entries within them). Please note that you cannot delete "Main database", and if that is your only sub-DB, you will be shown an error message when you click this button.

* **Clear all data**: Click this button to remove all video entries from the selected sub-DBs, but still keep the sub-DBs themselves.

* **Clear select data**: This function allows you to mass-delete data from selected fields within a given sub-database. PLEASE NOTE: Not all entry fields in AMV Tracker are mass-editable, and thus there are some fields which are not available in this function.

## Custom List operations
Custom Lists are lists of video entries that you can curate from entries within your database (videos can be added to a Custom List regardless of which sub-DB they reside in). This can be used to e.g. create playlists for yourself, or to easily group videos into "favorites" or "best of" categories.

* **Import Custom Lists**: If you used v1 of AMV Tracker, you can follow the prompts to import any Custom Lists you created in that version of the program. **PLEASE NOTE: This will only work properly if you use this function after having [imported data from a previous version of AMV Tracker](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#import-from-previous-version-of-amv-tracker) and setting that database as the current working database.**

* **Create new Custom List**: Create and name a new Custom List. You may also add a description, which will show up on the main window when you have selected the Custom List from the [basic filters](https://github.com/bsobotka/amv_tracker/wiki/Finding-videos#basic-filters).

* **Edit Custom List Details**: If you have created at least one Custom List, this function will allow you to both rename it and edit the description.

* **Delete Custom Lists**: Click this button to bring up all of your Custom Lists. You can then choose which list(s) you would like to delete. PLEASE NOTE: Deleting a Custom List <u>does not</u> remove any of its video entries from your database, it simply removes the Custom List itself.

# Tag management

![Search display](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-tag-management.png)

Tags are one of AMV Tracker's most powerful tools. Tags allow you to categorize your videos based on any number of criteria, which can make it incredibly easy to locate or isolate specific video entries at a later date. Smart and consistent usage of tags is important to having a database that is easy to navigate and parse. AMV Tracker allows you to create up to six individual tag groups, each of which can contain as many tags as you like. You are also able to add a "Tag description" that will display when you hover over the corresponding tag checkbox anytime you bring up a tag selection screen.

## Tag groups
These are the "containers" for various groupings of tags. An example can be seen in the above screenshot, which shows three defined tag groups: Genres, General tags, and FX tags (although you can create any groups that you like). AMV Tracker ships with a default "Genre" tag group, which you can completely change, add to, or remove from as you like. The "Rename" button beneath the list of tag groups allows you to rename the selected tag group. You cannot have multiple tag groups with the same name.

## Tags
This box lists out all of the tags that you have defined within the selected tag group (you must click on one of the tag groups to populate this list). You can add as many tags as you like to each tag group. Below the list of tags are a number of buttons:

* **Up/Down**: These buttons will move the selected tag up or down the list. The order that the tags are displayed in here determines the order that the tags will be displayed whenever you bring up a tag selection window elsewhere in AMV Tracker.

* **Sort alphabetically**: By default, as you add tags to the list, each new tag will be put at the bottom of the list. You can use this button to automatically sort all the tags alphabetically.

* **Add**: Click this button to add and name a new tag.

* **Remove**: Select a tag to enable this button. Click "Remove" to delete the tag from this tag group. **PLEASE NOTE: REMOVING A TAG WILL ALSO REMOVE THAT TAG FROM ALL VIDEO ENTRIES IT IS FOUND ON. THIS CANNOT BE UNDONE.**

* **Move**: If you want to move a tag from one tag group to another, click this button and select the tag group to move the tag to. This will also move that tag to the new tag field on all video entries that the tag is found on.

* **Rename**: Select a tag and click this button to rename it. The tag will be updated on all video entries it is found in within your database.

## Tag description
This is a free text entry field you can use to write a short description about what this tag denotes. It is entirely optional. Hovering your mouse over a tag checkbox in any tag selection window within AMV Tracker will pop up whatever you have written in here for that tag. You must click the "Save desc." button below the text box for any changes you make to the text in order for those changes to stick.

## Other tag functions
* **Set mutually exclusive tags**: Within tag groups, you can select tags to be "mutually exclusive", meaning if one tag is checked, one or more other tags are automatically disabled and cannot be selected on video entry. Making good use of this feature can greatly speed up tag entry and ensure consistent tag usage.

* **Custom tag logic**: You can define logic here which will automatically select tags based on what is filled out in other fields within a video entry. You can create as many rules here as you want. Only rules which have the "Enabled" checkbox checked on the right will be read; if unchecked, that rule will be ignored. Click the ![Add](https://github.com/bsobotka/amv_tracker/blob/main/md_images/icon-md-plus.png) button to create a new rule, and fill out the fields as directed. To initiate the custom logic as you are entering video information, see the "Apply custom logic" bullet point [here](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#my-ratingtagscomments).

# Library management

![Search display](https://github.com/bsobotka/amv_tracker/blob/main/md_images/settings-library-management.png)

This tab allows you to mass-edit specific data to easily correct misspellings, or to remove unused data. There are five different fields that contain this kind of data:
* Editor username
* Song artist
* Song genre
* Video footage
* Video source

Select any one of these to see all corresponding entries. Click on any one of them to either rename it to something different (all video entries in your database which have that data will be updated with the new name/spelling), or to delete it (that data will be cleared from all existing entries). PLEASE NOTE: Because "Primary editor username" is a required field on all video entries, you cannot delete usernames, you can only rename them.