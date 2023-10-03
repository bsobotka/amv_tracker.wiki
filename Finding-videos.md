Once you have entered some videos into AMV Tracker, you will want to be able to easily locate them later, especially as your database grows larger and larger. To facilitate this, AMV Tracker has many quick-and-easy-to-use search options. We'll start by looking at the left side of the main window:

![Left side filters](https://github.com/bsobotka/amv_tracker/blob/main/md_images/left-side-filters-1.png)

# Sub-DBs vs. Custom Lists radio buttons
## Sub-DBs radio button
At the very top of the left section in AMV Tracker, you'll see two radio buttons: "Sub-DBs" and "Custom Lists". Whichever one is clicked will determine which videos AMV Tracker can display to you at any given time. By default this is set to "Sub-DBs", and when it is set this way the dropdown box immediately beneath it will be enabled, allowing you to select which specific [sub-DB](https://github.com/bsobotka/amv_tracker/wiki/Settings#sub-database-operations) you will be searching through. You can then add other filters as described throughout the rest of this page. This is the setting you will probably use most of the time.

## Custom Lists radio button
If, however, you have the Custom Lists button checked, you will <u>not</u> be able to specify the sub-DB to search through, since videos associated with a [Custom List](https://github.com/bsobotka/amv_tracker/wiki/Settings#custom-list-operations) can be added from any sub-DB. You will also not be able to specify additional filters. Instead, you'll be shown a list of the Custom Lists you've created below the "Filter by" dropdown, and clicking any one of them will bring up all the video entries associated with that Custom List. 

# Basic filters
If you have the "Sub-DBs" radio button checked, you will have access to a number of "quick filters" in the "Filter by" dropdown that you can apply to easily identify videos by common search criteria. Below are each one of them in turn (please note, all below filters will <u>only apply</u> to the sub-DB selected in the dropdown immediately beneath the "Sub-DB" radio button):

* **Show all**: This is the default, and when selected it will display all the video entries in the selected sub-DB.

* **Custom list**: This will list out all the Custom Lists you have created, and clicking on one will display all the video entries in that Custom List from the selected sub-DB. If a Custom List has video entries from multiple sub-DBs, you can see all the video entries by clicking the "Custom Lists" radio button instead of "Sub-DBs". See the ["Custom Lists radio button"](https://github.com/bsobotka/amv_tracker/wiki/Finding-videos#custom-lists-radio-button) section above for more details on this.

* **Date added to database**: Gives a range of relative time frames for when videos were added to the database. Clicking any one of the listed options will display any videos added in the stated time frame. If you want to denote a specific date range instead of a relative one, please use [advanced filters]().

* **Editor username**: Shows all videos from this editor. If this editor is listed as an "additional editor" on a video entry, that video entry will also be displayed.

* **Favorited videos**: Shows all videos which either have the "Favorite" checkbox checked, or unchecked, depending on what you select.

* **My rating**: Shows all videos which have the selected My Rating.

* **Notable videos**: Shows all videos which either have the "Notable" checkbox checked, or unchecked, depending on what you select.

* **Song artist**: Shows all videos which have the selected song artist. Please note that the selected song artist must match <u>exactly</u> what is on the video entry, thus selecting "Linkin Park" would NOT also show video entries that have the artist name entered as "Linkin Park & Jay-Z".

* **Song genre**: Shows all videos which have the selected song genre.

* **Star rating**: Shows all videos which have a star rating that falls within the selected range.

* **Studio**: Shows all videos which have the selected studio.

* **Video footage**: Shows all videos which have the selected video footage as one of the sources listed on the video entry. This <u>will</u> show multi-source videos, so long as the selected video footage is explicitly listed on the entry.

* **Video footage (single source only)**: Shows all videos which have the selected video footage as the *only* listed source on that video entry.

* **Video length**: Shows all videos whose duration (in seconds) falls within the selected range.

* **Year released**: Shows all videos whose release date falls within the selected year.

# Stats for displayed videos and 'mass functions'

![Stats for displayed videos](https://github.com/bsobotka/amv_tracker/blob/main/md_images/stats-for-displayed-videos.png)

This box shows a handful of basic statistics on the videos displayed in the [video list](https://github.com/bsobotka/amv_tracker/wiki/Video-list-and-view-types#video-list), and updates as the makeup of the video list changes.

Below the stats box is a series of five buttons, all of which act on the specific list of videos that are currently displayed/being filtered. Let's walk through what each of them does:

* ![Play random](https://github.com/bsobotka/amv_tracker/blob/main/md_images/mass-function-play-random.png) **Play random video**: Randomly select a video from this list which is stored locally and play it. If there are no local video filepaths specified in any of the filtered video entries (see [this](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#sources-and-urls) for details on how to add a local filepath to a video entry), you will get an error message and no action will be taken.

* ![YouTube random](https://github.com/bsobotka/amv_tracker/blob/main/md_images/mass-function-yt-random.png) **Open random YouTube link**: Randomly select a video from this list which has a YouTube link specified and open that link. If there are no YouTube URLs specified in any of the filtered video entries (see [this](https://github.com/bsobotka/amv_tracker/wiki/Adding-videos-to-your-database#sources-and-urls) for details on how to add a YouTube URL to a video entry), you will get an error message and no action will be taken.

* ![Mass edit](https://github.com/bsobotka/amv_tracker/blob/main/md_images/mass-function-edit.png) **Mass edit**: 