## Deploying the developer’s environment ##
Follow the instructions [devenv](https://github.com/ProtocolONE/devenv)

## Registering a game ##
You will need the following resources for the app to work: 
 - Admin: Managing game settings and other Api features.
 - Api: Processing application requests. 
 - Auth: App authorization server.
 - Fs: File server.

For the sake of clarity, let’s assume that we have deployed the developer’s environment 
according to instructions [devenv](https://github.com/ProtocolONE/devenv).

This means we have the following resources:
 - http://admin.protocol.local:8080 
 - http://api.protocol.local:8080
 - http://auth.protocol.local:8080
 - http://fs.protocol.local:8080

First we open [Admin](http://admin.protocol.local:8080). The default user is “demo” with a password “demo”.

The menu on the left has a Content section and a number of subsections:
 - [Game](http://admin.protocol.local:8080/app/game/list)
 - [GameUI](http://admin.protocol.local:8080/app/gameui/list)
 - [GameHost](http://admin.protocol.local:8080/app/gamehost/list)
 - [Grid](http://admin.protocol.local:8080/app/grid/list)

You need to fill in all subsections in the indicated order.

### [Game] Section (http://admin.protocol.local:8080/app/game/list) ###
This section displays all games registered in the system. You can view the properties of existing games,
add or delete a game. 

Let’s add a new game by pressing Add New.

On the Main tab you set up the main settings of the game.
 - Name: Game name.
 - Alias: Technical name of the game used for generating links, marketing statistics, etc.
          Alphanumeric characters only [A-z0-9].
 - Genre: Game genre. 
 - Shortcut: The game mark used for displaying in applications. See the “Creating a Shortcut” section below.
 - Is Published In App: If this option is off, the game will be displayed only in the test version of the application.
                        No other users will see it. This is useful for testing a game that has not yet been published.
 - Is Runnable: If this option is off, the game cannot be downloaded and run. The game can be displayed in 
                the application, but it will have a special behavior. 
 - Description: Description of the game. Not used in the application.
 - Text For Catalog: Not used in the application.
 - Social Groups: This section is used to set up links to social networks displayed as buttons on the game page.
 - Developer: The game developer. Not used in the application.
 - Publisher: The game publisher. Not used in the application.
 - Release Date: Not used in the application.
 - Obt Start Date: Not used in the application.
 - Client Download Url: Not used in the application.
 - Official Site: Not used in the application.
 - Forum Url: Link to the game forum. If specified, there will be a Forum button on the game page in the application. 
 - Wiki Url: Not used in the application.
 - Support Url: Not used in the application.
 
On the Images tab, you need to upload the corresponding images in the specified sizes.
 
Creating a Shortcut
In this section, the game can be marked with an icon. The application supports two icon types: “hit” and “new”. The icon name
is arbitrary. You can choose one of the two aliases:
 - hit: to mark a top rating game    
 - new: to mark a new game

Creating Social Groups
To add a link to a social page using the Add New button, you need to put a link into the Url field and select 
a social network category.
The social network category also needs to be added, for this you must specify the name of the social network and its alias.
The application displays the alias on the social network icon. The following types are supported:
 - fb - https://www.facebook.com/
 - vk - https://vk.com
 - yt - https://www.youtube.com/
 - ok - https://ok.ru/
 - gp - https://plus.google.com/
 - tw - https://twitter.com
 - mm - https://my.mail.ru/
 

### [GameUI] Section (http://admin.protocol.local:8080/app/gameui/list) ###
In this section you need to add all games that must be displayed in the application. 
Add the game you’ve created using the Add New button in the previous section and fill in the additional parameters you need 
displayed.

 - Game: Select the game you want displayed from those created in the Game section. 
 - Sort Priority: Used to determine the order of games in the list.
 - Maintenance Proposal1, Maintenance Proposal2: Here you can assign games to be displayed in a special advertising widget
    during maintenance. The player will be offered to try these when the game they’ve chosen is unavailable.
    
 - Widget List: Not used [UNDONE]
 - Logo Text: Short description of the game. Not used [UNDONE]
 - Mini Tool Tip: A brief description of the game shown in the advertising window during maintenance.
 - About Game: Full description of the game. Displays on the game page.
 - Short Description: Brief description of the game. A short line next to the game title.
 
 Images:
 - Image small: Picture of the game used on the All Games tab. Not used [UNDONE] 
 - Image horizontal (small): Picture of the game used in maintenance widgets or in “Bored? Try these” windows. Image size 
   must be 188х93.
 - Image logo (small): Game logo on transparent background used in pop-up windows. Size not fixed, 
   about 86х52.
 - Image Popup Art: Background of pop-ups after installing the game and of the “never played” reminder. 
   Size: 238х288. 
 - Background in app: Background of the game in the application. Size 1000х600.
 

### [GameHost] Section (http://admin.protocol.local:8080/app/gamehost/list) ###
In this section you set the game parameters necessary to install and run the game. 
You need to add an entry for each of the games from the GameUI section.
Let’s add the game you’ve created earlier using the Add New button.

 - Game: Select a game from those created in the Game section to add information on how to download and launch it.
 - Has Download Path: This option specifies whether the user has to download the game to a separate folder before installing. 
   Use this option for games distributed in the form of archives. See section “Preparing a Game Image”.
 - Download Torrent Direct Url: Game download link. See section “Preparing a Game Image”.
 - Folder Name: Name of the disk folder the game will be downloaded to by default (when not specified by the user).
 - Game Size: Size of the game in Mb. Used to check the disk space required for installation.
 - Dependency List: Specifies the dependencies that need to be installed with the game. See below.
 - Extractor Type: Game archiver. The app supports the following types:
    * 3A3AC78E-0332-45F4-A466-89C2B8E8BB9C: The game is not archived.
    * D9E40EE5-806F-4B7D-8D5C-B6A4BF0110E9: The game build is in a 7-zip archive.
   For more information, go to “Game Build Preparation”.
 - Execute Url: Game launch path. For more on the format, see “Game Launch Path Format” section below.
   For example: exe:%gamePath%/bin/client.exe?workingDir=%gamePath%/bin/args=%login% %token% 300002010000000000 login
 - Download Hooks: Determine the expansions of the game download system. Can be left blank by default. 
   For more details, see section “Download System Extensions” [UNDONE]
 - Executor Hooks: Determine the expansions of the game launch system. Can be left blank by default.
   For more details, see section “Launch System Extensions” [UNDONE]
 
#### Game Launch Path Format ####
The game launch string has standard [URI] format (https://tools.ietf.org/html/rfc3986)

[Scheme](https://tools.ietf.org/html/rfc3986#section-3.1): Determines the type of the game launch. Supported types:
 - http, https: Used to launch browser games. When launched, the transferred URL is opened in the default 
   browser.
 - exe: Used to launch standard games.
 
[Path](https://tools.ietf.org/html/rfc3986#section-3.3): Path to the executable game file. 

[Query](https://tools.ietf.org/html/rfc3986#section-3.4): Additional parameters necessary for game launch.
Parameters used:
 workingDir - sets the working directory used to launch the game.
 args - command line parameters transmitted when the game starts.
 
In the path to the executable file and working folder, the substring “%gamePath%” (without quotes) is replaced with the actual
path to the game installed on the user’s computer.  

Example:
 Url: “exe:%gamePath%/bin/client.exe?workingDir=%gamePath%/data/&args=300002010000000000 login”
 
 To start the game, an executable file will be launched relative to the root directory: “bin/client.exe”
 A working folder will be set relative to the root directory: “data”.
 Command line parameters: “300002010000000000 login”.
[UNDONE] Adding authorization parameters

### [Grid] Section (http://admin.protocol.local:8080/app/grid/list) ### 
In this section you configure the application desktop. The desktop is made up of 3x4 virtual cells.
Buttons that start games can be placed in these cells. You can allot to each game from 1 to 3 cells horizontally
and from 1 to 4 vertically. Having determined the size of the button in virtual cells, you need to upload an image 
of corresponding size.

The dimensions of images you upload must comply with standard block sizes:
 * 1x1—254x98
 * 1x2—254x198
 * 1x3—254x298
 * 1x4—254x398
 * 2x1—510x98
 * 2x2—510x198
 * 2x3—510x298
 * 2x4—510x398
 * 3x1—766x98
 * 3x2—766x198
 * 3x3—766x298
 * 3x4—766x398

You can register several desktops. You can set the active one by selecting the Is Active option.
Let’s add the main desktop for one game by pressing Add New.
 - Name: Desktop name for your convenience.
 - Is Active: Determines, which desktop is used in the app. We only have one for now, so we activate it.
 - Grid: Add a grid cell by pressing Add New.
 
Adding a cell
 - Game: The game that will be activated when this cell is clicked.
 - Image: Image on the button. For a 3x4 button size, load a 766x398 image.
 - Row: Position of the upper left corner. Determines the row where the button starts. The first row is number 1. 
   For example, let’s set 1.
 - Col: Position of the upper left corner. Determines the column where the button starts. The first row is number 1.
   For example, let’s set 1.
 - Width: Button width in cells. Maximum width is 3.
   For example, let’s set 3. 
 - Height: Button height in cells. Maximum height is 4.
   For example, let’s set 4.
   
Having added the necessary number of cells, we create a desktop by pressing the Create button.

### Additional Sections in Admin ###
The application has a number of features that can also be configured in [Admin] (http://admin.protocol.local:8080).

#### News in the App ####
A newsfeed is displayed on the game page in the application. News can be added via the section 
[News](http://admin.protocol.local:8080/app/news/list)

News parameters:
 - Game: The game the news is about.
 - Title: Title of the announcement.
 - Announcement: Body of the announcement. Only short messages. No HTML editing. Links are allowed.
 - Is Sticky: Flags a pinned announcement. News pieces in the application are sorted by date of creation 
   and by this parameter. If this option is on, the announcement will be on the top of the list.
 - Image for APP: Illustration for the announcement. Not displayed unless added. Size: 160х130.
 
 
#### Game maintenance ####
You can schedule maintenance for any game in the 
[Maintenance] section (http://admin.protocol.local:8080/app/maintenance/list). During this period, users will 
see a special widget containing maintenance dates and a short note on its purpose. 
Game launch during maintenance is limited. To circumvent this restriction, use the shortcut Ctrl+Shift+M 
on the game page.

Maintenance parameters:
 - Game: The game undergoing maintenance.
 - Start Date: Start of maintenance.
 - End Date: End of maintenance.
 - Title: Title of the maintenance widget.
 - Announcement: Body of the announcement. Only short messages. No HTML editing. Links are allowed.
 - Is Sticky: If not flagged, maintenance information will appear only after downloading the game.
   If flagged, it will be displayed during the whole maintenance period.
 - Image for APP: Illustration for the announcement. Not displayed unless added. Size: 160х130.
 - News Title: Title of the maintenance announcement.
 - News Text: Text of the news.
 - News Link: Link to the website with a more detailed description of the maintenance goals.

#### Advertising banners ####
Advertising banners are displayed in the header of the news screen and in the game launch widgets. The section they are configured in is
[Banner](http://admin.protocol.local:8080/app/banner/list).

Banner examples:
 - Game: The advertised game.
 - ImageApp: The advertising image. Size: 590х150.
 - Link: Url that opens when the ad is clicked.
 - Description: Optional text over the image.

#### Screenshot and Trailer Gallery ####
In the About the Game section, screenshots from the game or video materials can be displayed. 
They can be added in the [Gallery] section (http://admin.protocol.local:8080/app/gallery/list).

To display a video, add a link to it using the mp4 parameter.
To display a screenshot, use Image.
The video must be in mp4/H.264 format. Image and video size must be 590х330.

Parameters:
 - Game: The advertised game.
 - ImageApp: Screenshot from the game.
 - Preview - Preview for the video at the mp4 link you’ve added.
 - Mp4: Link to the video.


#### Pop-up Announcements ####
The application can notify the user about events with a small pop-up in tray or a large window that covers
the entire screen. You can add announcements in the section
[Announcement](http://admin.protocol.local:8080/app/announcement/list)

Announcements are subject to a complex system of rules designed to avoid annoying the user. The first notice can be displayed
when the app has been running for 30 minutes. Advertising is shown no more than once every 12 hours.

Parameters:
 - Game: The game in question.
 - Start Time: Announcement display start date.
 - End Time: Announcement display end date. 
 - Image: Announcement image. Dimensions for small announcements must be between 238х220 and 238х308, 
           for big announcements—900х500.
 - Url: Link opened when pressing the button.
 - Text: Announcement text.
 - Text On Button: Button text.
 - Size: Size of the announcement.
   * Small: A small block in the system area, from 238x220 to 238x308.
   * Big: Big announcement on top of all windows, 900x500.
  - Button Color: Background color for large announcements buttons. The application supports two:
   * Green
   * Orange

#### Windows Themes ####
The application allows you to display, download and install Windows themes since version 7.
The corresponding section in the application is displayed only after adding themes to the admin section 
[Theme] (http://admin.protocol.local:8080/app/theme/list).

Theme parameters:
 - Name: Theme name.
 - Image: Theme icon in the app. Size: 370х200.
 - File: Theme pack with the extension 
   [.themepack](https://docs.microsoft.com/en-us/windows/desktop/controls/themesfileformat-overview)

## Downloading the Launcher ##

Releases are available on [github.com](https://github.com/ProtocolONE/cord.app/releases)

## Launcher Configuration ##

Application settings are located in the application root in Config.yaml file format 
[YAML](http://yaml.org/spec/1.2/spec.html)

File example:

    organizationName: 'ProtocolOne'
    applicationName: 'Launcher'
    auth:
        debug: false
        url: 'http://auth.protocol.local:8080'
        version: 'v1'
        localWebSocketUrl: 'ws://wss.protocol.one'
    api:
        debug: false
        url: 'http://api.protocol.local:8080'
        version: 'v1'
    support:
        url: 'http://google.com'

Description of parameters:
 - organizationName, applicationName: Names of the organization and the app. 
 Used for generating standard paths and registry keys. 
 - auth: Athorization setup section:
   * debug: Logging authorization requests into the log file (true/false).
   * url: Authorization server address.
   * version: Authorization version. At the time of writing, the version used is v1.
   * localWebSocketUrl: Localweb socket address used by the application to get information about the results 
     of OAuth authorization. Domain must resolve at 127.0.0.1. Domain is only needed for SSL protocol. In this case 
     you need to obtain certificates for this domain and add them to parameters. See section “SSL Web socket for OAuth”.
 - api: Section with RestApi server settings.
   * debug: Logging API requests into the log file (true/false).
   * url: API server address.
   * version: API version. At the time of writing, the version used is v1.
 - support: Support button displayed in the application header. After clicking on the button a link from the
   url parameter opens. If the link is empty or missing, the button is not displayed.


## Game Build Preparation ##
Preparation of the game build for downloading by the application is carried out using the console utility Gnaulg

[UNDONE] Can be downloaded here:

First we need the game identificator. 
Go to admin in the [Game] section (http://admin.protocol.local:8080/app/game/list).
In the line with the necessary game remember the value in the ID column. It will be required for naming files and 
specifying identifiers in the settings. For example let’s take the value gameId =`5bcd6c3a2e319800065e6a02`.

### Preparing the torrent tracker configuration file ###

Configuration file example:

    <?xml version="1.0" encoding="utf-8"?>
    <!-- Sample torrent config -->
    <TorrentConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
      <fileName>5bcd6c3a2e319800065e6a02.torrent</fileName>
      <pieceLength>0</pieceLength>
      <tierAnnounceList>
        <string>http://tracker.tst.local/announce.php</string>
      </tierAnnounceList>
      <websidsAnnounceList>
        <string>http://fs.protocol.local:8080/update/ad/</string>
      </websidsAnnounceList>
      <comment>Game 0 A.D. </comment>
      <publisher>Nicolas Auvray</publisher>
      <dhtEnabled>true</dhtEnabled>
    </TorrentConfig>

Parameters in the file:
 - fileName: Name of the torrent file obtained when generating the build. The name must be <gameId>.torrent
           In this example, it should be “5bcd6c3a2e319800065e6a02.torrent”.
 - pieceLength: Size of the piece used when generating the torrent file. If set to 0, the size of the piece is selected 
              automatically.
 - tierAnnounceList: List of trackers where the torrent file will be registered. 
 - comment: Torrent file description.
 - publisher: The game publisher.
 - dhtEnabled: True/false values. Whether downloading the game from other clients using DHT is allowed. The default setting is “on” (true).
 - websidsAnnounceList: List of [Web-sids](http://bittorrent.org/beps/bep_0019.html). 


### Game Build Preparation ###

The app supports 3 channels for each game: live, pts, tst.
By default, customers download the game from the live channel, so let’s see how to prepare a build for this channel.

Create a new “live” directory—the name must match the selected channel.
Copy the finished game build to the “live” folder.

Now you need to run gnaulg to form the build in the command line.

All valid parameters:
 - /sourceDir:<string>         Source directory path. (short form /sd)
 - /outputDir:<string>         Output directory path. (short form /od)
 - /outputFile:<string>        Output crc file name. Default value:'update.crc' (short form /of)
 - /checkExtension:<string>    Comma separated file extension for important file. Default value:'exe,dll,bin'
                               (short form /cext)
 - /importantFiles:<string>    Comma separated file list for mark as important file. (short form /impf)
 - /torrentConfig:<string>     Torrent config file. Default value:'' (short form /tc)
 - /registryConfig:<string>    Registry file to import. Default value:'update.reg' (short form /rc)
 - /ignoreFiles:<string>       Ignore file list with comma as delimiter. (short form /if)
 - /noArchive:<string>         Don't archive files. Default value:'' (short form /noa)
 - /ignoreHidden:<string>      Skip hiden files in update.crc and torrent. Default value:'' (short form /ih)
 - /threads:<int>              Number of thread during update.crc hashing. Default value:'1' (short form /th)
 - /fingerprintMd5[+|-]        If set update will contain <filename>.md5 finger print for each file  
                               Default value:'-' (short form /fpmd5)
 - /versionFilePath:<string>   Relative path to file PE with VersionInfo. Default value:'' (short form /verFile)
 - /versionFilePath1:<string>  Relative path to file PE with VersionInfo. Default value:'' (short form /verFile1)
 - /versionFilePath2:<string>  Relative path to file PE with VersionInfo. Default value:'' (short form /verFile2)
 - @<file>                     Read response file for more options
 
The necessary minimum for creating a game build on the live channel:
    
    gnaulg /sd:"С:\Game\src\live" /od:"С:\Game\update\live" /tc:"С:\Game\src\live-config.xml" /noArchive:1
      

 - /sd:"С:\Game\src\live" - Full path with source of game distributive
 - /od:"С:\Game\update\live" - Full path for output directory with game distributive.
 - /tc:"С:\Game\src\live-config.xml" - Full path to config of torrent creation    
 - /noArchive:1 - Не упаковывать файлы игры в 7-zip архив. 

If you do not specify the noArchive parameters, the game build will be compressed by the 7zip archiver,
otherwise the game will be downloaded uncompressed.
Depending on this parameter in the game settings, you need to select the correct type of extractor
in the [GameHost] section (http://admin.protocol.local:8080/app/gamehost/list):
 - Extractor Type: Archive options of the build:
    * 3A3AC78E-0332-45F4-A466-89C2B8E8BB9C: Game build is not compressed.
    * D9E40EE5-806F-4B7D-8D5C-B6A4BF0110E9: The game build is in a 7-zip archive.
 - Has Download Path: Must be on if the build is compressed, otherwise it’s off.
    

The prepared game build in the С:\Game\update\live folder needs to be uploaded to any public web server.

For testing purposes, you can use the file server that is part of the developer environment package 
[devenv](https://github.com/ProtocolONE/devenv).

For that you need to copy all contents from С:\Game\update\live to the folder 
`protocol-dev/updaterfiles/<gameName>/live`

<gamename>: Game name of your choice. Let’s take “ad”, for example.

After copying, the game files will be available at http://fs.protocol.local:8080/update/ad/live/
In the torrent configuration, find the websidsAnnounceList parameter and add a link to this web seed:
`http://fs.protocol.local:8080/update/ad/`

Important: The link to the web seed must not contain the selected channel name (“live” in this example). 
