![](https://github.com/senselogic/ATLAS/blob/master/LOGO/atlas.png)

# Atlas

Notion-like navigation plugin for Obsidian.

![](https://github.com/senselogic/ATLAS/blob/master/SCREENSHOT/atlas_1.png)

![](https://github.com/senselogic/ATLAS/blob/master/SCREENSHOT/atlas_2.png)

## Description

This plugin allows to emulate Notion's navigation behavior by :
*   Adding a persistent bar over the title with :
    *   a breadcrumb to open and create parent notes;
    *   a button to reveal the note in the tree view;
    *   a button to open the note parent folder;
    *   a button to open the note data folder, if any;
    *   a button to create the note folder;
    *   a button to create a child note.
*   Adding a child note link list below the title, sorted in alphabetical order.
*   Adding tree view contextual menu options to :
    *   create a folder note;
    *   create a note folder;
    *   create a child note.
*   Keeping the note and its folder together in the tree view, sorted in either :
    *   natural alphabetical order;
    *   reverse natural alphabetical order;
    *   creation time order;
    *   reverse creation time order;
    *   modification time order;
    *   reverse modification time order.

The tree view can thus remain hidden most of the time, since the editing view is now also used for navigation and note creation.

## Installation

*   In your vault folder, create a `.obsidian/plugins/atlas` subfolder.
*   Copy `main.js`, `manifest.json` and `styles.css` inside this subfolder.
*   Enable the Atlas plugin from the `Community plugins` settings panel.

## Usage

This plugin is meant to be used :

*   On a Notion vault converted with [Topaz](https://github.com/senselogic/TOPAZ) :
    ```sh
    topaz --fix-paths --fix-newlines --fix-video-links --fix-titles --fix-indexes NOTION_EXPORT_FOLDER/ OBSIDIAN_VAULT_FOLDER/
    ```
*   In synergy with the following plugins :
    *   Local Images Plus :
        *   Show notification : yes
        *   Disable additional commands : no
        *   Automatic processing : yes
        *   Automatic processing interval : 5
        *   Number of retries for every single attachment : 2
        *   Process all new markdown files : yes
        *   Process all new attachments : yes
        *   Use MD5 for new attachments : no
        *   Download unknown filetypes : no
        *   Compress web images : no
        *   Compress pasted images : no
        *   Compression type : WebP
        *   Image Quality  : 80
        *   File size lower limit in Kb : 0
        *   Exclusions : cnt|php|htm|html
        *   Preserve link captions : yes
        *   Add original filename or Open file tag : no
        *   Include : md|canvas
        *   Removes files completely : no
        *   How to write paths in tags : Relative to note
        *   Date format : YYYY MM DD
        *   Folder to save new attachments : Next to note in the folder specified below
        *   Move/delete/rename media folder : yes
        *   Media folder : ${notename)
        *   Debug : no
    *   Autoplay & Loop
        *   Autoplay Audio : yes
        *   Single Audio Playback : yes
        *   Pause Audio Out of View : yes
        *   Loop Audio : yes
        *   Mute Autoplayed Audio : no
        *   Autoplay Video : true
        *   Single Video Playback : true
        *   Pause Video Out of View : true
        *   Loop Video : true
        *   Mute Autoplayed Video : true

## Limitations

*   The folder note must have the same name as its folder.
*   The parent and child note lists appear after the note content.
*   The sort order is updated when Obsidian is restarted.

## Known issues

Due to Obsidian's somewhat capricious behavior :
*   Parent note links and buttons sometimes require a second click;
*   Child note lists are not always refreshed immediately.

## Version

1.0

## Author

Eric Pelzer (ecstatic.coder@gmail.com).

## License

This project is licensed under the GNU General Public License version 3.

See the [LICENSE.md](LICENSE.md) file for details.

