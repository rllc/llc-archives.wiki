# Requesting a key
Fill out the form [here](https://docs.google.com/forms/d/1xOk9luChBXqz_e6zU_dzX4r2DNQbBwP4DhezVQgUPLY/viewform?usp=send_form) to request an Amazon S3 bucket to be created on your behalf.

The Amazon Web Service (AWS) access keys for the Amazon S3 bucket will sent to the email used to setup the account in an encrypted zip file.  The password will be given over the phone.

# Downloading the amazon client
After the keys for the AWS access keys have been provided, download and install the Amazon Web Service (AWS) command line client per the instructions on the <a href="https://aws.amazon.com/cli/" target="_blank">download page</a>

![Amazon Client Interface](https://github.com/rllc/llc-archives/blob/master/help/1.png)

This client will be used to synchronize the files from the local computer to the Amazon S3 storage.
### :warning: TODO : explain briefly what this client does -- Is above sufficient?

# Configuring the client
Once the client is installed bring up a command window (cmd) application in Windows:

![Bring up a command window.](https://github.com/rllc/llc-archives/blob/master/help/2.png)

and execute the following commands:
```bash
aws configure
```

enter your access key id and secret access key
```bash
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```
### :warning: TODO : Where does the user get the AWS access key and AWS secret access key?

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
In Rockford's case the amazon S3 synchronize will start with the 'Sermons' folder, it will examine the 'Sermon' folder and all it's sub-folders and synchronize all MPS3 files with the Amazon S3 storage for Rockford.

Only the current year and previous year should be archived.  In this example; in the year 2016 a new folder named 2016 would be created and the 2014 folder would be moved to an 'archived' folder, again you can feel free to use any directory structure you want.  A separate Amazon S3 bucket and synchronization command will be used to archive prior years.

### :warning: TODO : Explain directory structure more fully, and how the sync process works

# MP3 Metadata scanning

The archived sermons project relies entirely on files being in MP3 format, and metadata being in a certain format.
This is the format Rockford has used, and is the expected format:

mp3 tag field | parsed as
------|----------------
Track Title | date + time
Album Title | Bible text
Artist Name | Minister (Last Name, First Name)
comment | event

Until https://github.com/rllc/llc-archives/issues/3 has been implemented, this format must be followed or metadata about your sermons will not be displayed on the webpage.

### Examples

Track Title | Album Title| Artist Name| Comment
------|-------|--------|-------
04/05/2015 | Mark 16:1-7 | Lehtola, Joe |
05/24/2015 6:30 PM | Luke 2:1-14 | Sorvala, Rocky |
4/2/2015 7:00 PM | | Jurmu, Jim | St. John's Service

If a date is unable to be parsed metadata, an attempt is made to parse the date from the filename. Rockford uses the filename convention of : 

#### YYYYMMdd_(First Initial)(Last Name).mp3

### Examples

* 20150517_RNevala.mp3
* 20150503_RWaaraniemi.mp3
* 20150320_MLohi.mp3

If a minister name is not found in the mp3 file metadata, an attempt is made to extract the last name from the filename and execute a lookup in the minister database to see if a match can be found.

Ultimately, *it is important to review mp3 file metadata before uploading them to ensure accurate data*.

In the example below the Windows properties of the MP3 was used to update the MP3 metadata.  To get to the MP3 properties right click on the MP3 file and select properties
![Right Click on MP3 to edit properties.](https://github.com/rllc/llc-archives/blob/master/help/3.png)

Enter the following information on the Details tab of the MP3 properties:
![Edit MP3 properties.](https://github.com/rllc/llc-archives/blob/master/help/4.png)

*NOTE* windows doesn't follow the ID3 format for MP3 files so 'Track Title' is  'Title', 'Album Title'  is 'Album', 'Artist Name' is 'Contributing artist' in this example

# Uploading Sermons
use the `aws` client to synch a local directory full of files to your remote bucket on amazon.

### Example sync command
```bash
aws s3 sync "C:/Sermons/" s3://congregation_name-archives/ --exclude "*" --include "*.mp3"
```

The figure below shows an example, this will sync all the MP3 files in the 'TEST' folder and it's sub-folder to Amazon S3 storage.
![Example AWS Sync Command.](https://github.com/rllc/llc-archives/blob/master/help/5.png)

:warning: :exclamation: **Note** : this is NOT a one time operation - you will need to run this command each time you have new files to upload. This can be automated by scheduling this task to be executed on a timer.

See the [amazon documentation](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html) for further instructions

Instructions on adding scheduled tasks for Windows are available<a href="https://github.com/rllc/llc-archives/blob/master/help/Schedule_Task_For_Windows.pdf" target="_blank">here</a>.
### :warning: TODO : Add instructions for linux scheduled tasks (see https://github.com/rllc/llc-archives/issues/20)

# Linking to the archived sermons webpage

The archived sermons can then be accessed at the following URL:
https://llc-archives.herokuapp.com/#/congregations

A link to this site will need to be added to the congregations homepage.