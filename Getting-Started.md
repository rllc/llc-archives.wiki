# Requesting a key
Fill out the form [here](https://docs.google.com/forms/d/1xOk9luChBXqz_e6zU_dzX4r2DNQbBwP4DhezVQgUPLY/viewform?usp=send_form) to request an Amazon S3 bucket to be created on your behalf.

The Amazon Web Service (AWS) access keys for the Amazon S3 bucket will sent to the email used to setup the account in an encrypted zip file.  Once the email has been received, save the attached zip file to your computer. The password to the zip file will be given over the phone via text message. 

# Downloading the amazon client
After the keys for the AWS access keys have been provided, download and install the Amazon Web Service (AWS) command line client per the instructions on the <a href="https://aws.amazon.com/cli/" target="_blank">download page</a>. You will see 2 choices, 64-bit or 32-bit. If you’re sure your machine has a 64-bit processor (most modern computers do) choose the 64-bit version. Otherwise choose the 32-bit version.

![Amazon Client Interface](https://github.com/rllc/llc-archives/blob/master/help/1.png)

This client will be used to synchronize the files from the local computer to the Amazon S3 storage.

# Configuring the client
Once the client is installed bring up a command window (cmd) application in Windows:
Start -> type cmd or Start -> Run -> type cmd 

![Bring up a command window.](https://github.com/rllc/llc-archives/blob/master/help/2.png)

and execute the following commands in the Command Prompt window:
```bash
aws configure
```

Open the encrypted zip file with the password provided. 
Enter your access key ID and secret access key you received via the previous instructions into the command window. **Copy and paste the keys rather than typing them in.**

```bash
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: 
Default output format [None]: json
```

(Default region name and Default output format can be ignored)
The Amazon Web Service (AWS) command line client should now be ready for use.

If you get the following message, “ ‘aws’ is not recognized as an internal or external command, inoperable program or batch file.” Try closing the command window and opening it again.  If that does not work restart your computer and run the “aws configure” command again.

# Directory Structure
You are free to store your files in whatever directory structure you wish. The amazon S3 client has a synchronization tool that will examine a local directory and sync it with a remote amazon S3 bucket.

Rockford has the following directory structure:
```
/ Sermons
    |----2015
           |---- 20150403_FLast.mp3
           |---- 20150503_FLast.mp3
           |---- 20150603_FLast.mp3
    |----2014
           |---- 20140103_FLast.mp3
```
In Rockford's case the Amazon S3 synchronize will start with the 'Sermons' folder, it will examine the 'Sermons' folder and all it's sub-folders and synchronize all MP3 files with the Amazon S3 storage for Rockford.

Only the current year and two years prior should be archived.  In this example; in the year 2016 a new folder named 2016 would be created and the 2013 folder would be moved to an 'archived' folder, again you can feel free to use any directory structure you want.  A separate Amazon S3 bucket and synchronization command will be used to archive prior years.

# MP3 Metadata Scanning

The archived sermons project relies entirely on files being in MP3 format, and metadata being in a certain format.
This is the format Rockford has used, and is the expected format:

mp3 tag field | parsed as
--------------|----------------
Track Title   | date + time
Album Title   | Bible Text **(see Note below)**
Artist Name   | Minister (FirstName LastName)  **(see Note below)**
Comment       | Event

**Note** To ensure consistency with sorting and searching, please use the correct Bible Book abbreviations instead of the complete Book name.  The Bible Book Abbreviations are located <a href="https://github.com/rllc/llc-archives/blob/master/help/BibleBookAbbreviations.pdf" target="_blank">here</a>.

**Note** To ensure consistency with sorting and searching, please use the correct ministers name.  The current list of Northern American ministers can be found on the LLC website <a href="http://www.llchurch.org/userfiles/files/MinistersNames.pdf" target="_blank">here</a>.

Until https://github.com/rllc/llc-archives/issues/3 has been implemented, this format must be followed or metadata about your sermons will not be displayed on the webpage.

### Examples

Track Title | Album Title| Artist Name| Comment
------|-------|--------|-------
04/05/2015 | Mark 16:1-7 | Joe Lehtola |
05/24/2015 6:30 PM | Luke 2:1-14 | Rocky Sorvala |
4/2/2015 7:00 PM | | Jim Jurmu | St. John's Service

If a date is unable to be parsed metadata, an attempt is made to parse the date from the filename. Rockford uses the filename convention of : 

#### YYYYMMdd_(First Initial)(Last Name).mp3

### Examples

* 20150517_RNevala.mp3
* 20150503_RWaaraniemi.mp3
* 20150320_MLohi.mp3

:warning: :exclamation: **Note** **It is very important to review mp3 file metadata before uploading your sermon file to ensure accurate data.**

# Edit MP3 Metadata In Windows

In the example below the Windows properties of the MP3 was used to update the MP3 metadata.  To get to the MP3 properties right click on the MP3 file and select properties
![Right Click on MP3 to edit properties.](https://github.com/rllc/llc-archives/blob/master/help/3.png)

Enter the following information on the Details tab of the MP3 properties:
![Edit MP3 properties.](https://github.com/rllc/llc-archives/blob/master/help/4.png)

:warning: :exclamation: **Note** Windows doesn't follow the ID3 format for MP3 files so in this example:
* **Track Title** is  **Title**
* **Album Title**  is **Album**
* **Artist Name** is **Contributing Artist**

# Edit MP3 Metadata In Audicity


An alternate to this is to download and install the Audacity applications located <a href="http://www.audacityteam.org/" target="_blank">here.</a>  Audacity can also be used to edit the sermons.  The figure below shows an example of setting the MP3 metadata properly for a sermon.

![Using Audacity.](https://github.com/rllc/llc-archives/blob/master/help/4e.png)

# Edit MP3 Metadata In mp3tag

An alternate to this is to download and install the MP3 tag windows applications located <a href="http://www.mp3tag.de/en/" target="_blank">here.</a>

Here are the steps to use this tool.
* Right-Click on the MP3 file and click MP3tag

![Using MP3 Tag.](https://github.com/rllc/llc-archives/blob/master/help/4a.png)

* Click the Filename in the list.

![Using MP3 Tag.](https://github.com/rllc/llc-archives/blob/master/help/4b.png)

* Enter the Date, Speaker and Text under the Title, Artist, Album, and Comment fields (see example below.)

![Using MP3 Tag.](https://github.com/rllc/llc-archives/blob/master/help/4c.png)

* Right-click the file and click 'Save Tag'

![Using MP3 Tag.](https://github.com/rllc/llc-archives/blob/master/help/4d.png)

# Uploading Sermons
use the `aws` client to synch a local directory full of files to your remote bucket on amazon.

### Example sync command
```bash
aws s3 sync "C:/Sermons/" s3://congregation_name-archives/ --exclude "*" --include "*.mp3"
```
The figure below shows an example, this will sync all the MP3 files in the 'TEST' folder and it's sub-folder to Amazon S3 storage.
![Example AWS Sync Command.](https://github.com/rllc/llc-archives/blob/master/help/5.png)

:warning: :exclamation: **Note** : This is NOT a one time operation - you will need to run this command each time you have new files to upload. This can be automated by scheduling this task to be executed on a timer.
Instructions on adding scheduled tasks for Windows are available<a href="https://github.com/rllc/llc-archives/blob/master/help/Schedule_Task_For_Windows.pdf" target="_blank">here</a>.
### :warning: TODO : Add instructions for linux scheduled tasks (see https://github.com/rllc/llc-archives/issues/20)

The sync command example shown above can also be copied into Notepad, modified for your own local folder structure, and saved as a batch file. Following is an example of Outlook’s batch file:

![Example AWS Sync Batch File.](https://github.com/rllc/llc-archives/blob/master/help/6.png)

The file must be saved with a .bat filename extension as noted in the above image. 
Save the file to your desktop or elsewhere and create a desktop shortcut: 
Thereafter each time you have sermon files to upload to the server, just run the Sync batch file.

See the [amazon documentation](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html) for further instructions

### List All Sermons On S3 Server
```bash
aws s3 ls s3://congregation_name-archives/ --recursive

aws s3 ls s3://glendale-archives --recursive
  2016-06-04 23:22:03   22011968 2016/20160522_PHuhta.mp3
  2016-06-05 12:58:00   15233191 2016/20160605_KWuollet.mp3
```
### Removing A Sermon From The S3 Server
```bash
aws s3 rm s3://congregation_name-archives/folder/YYYYMMDD_FLname.mp3
```
You will need to give the rm command the full filename and the path. An example is shown below of deleting a single sermon.  This is one of the sermons which showed up from the 'ls' command above.
```bash
aws s3 rm s3://glendale-archives/2016/20160522_PHuhta.mp3
```


# Linking to the archived sermons webpage

The archived sermons can then be accessed at the following URL:
https://llc-archives.herokuapp.com/#/congregations

A link to this site will need to be added to the congregations homepage.