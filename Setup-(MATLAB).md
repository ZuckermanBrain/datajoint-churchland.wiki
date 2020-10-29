## Install DataJoint

Download the mltbx file from the [DataJoint GitHub](https://github.com/datajoint/datajoint-matlab/releases/tag/v3.3.2) then execute the file. The dependencies will be installed via prompt in the command window the first time you run DJ.


## Install pipeline files

### Option 1 (Contributors)

You can download the pipeline files and stay up to date with new releases using git. For this, all you will need is a personal GitHub account. Then complete the following steps.

1. **Fork the main repo.** Sign in to your GitHub account, navigate to https://github.com/ZuckermanBrain/datajoint-churchland, and click `fork` in the top-right corner of the page.

2. **Clone your fork.** On your local machine, navigate to the directory where you want to store the pipeline files. Create a clone (i.e., a local copy) of _your forked repo_ by launching a terminal session and entering
```console
$ git clone https://github.com/YOUR_USERNAME/datajoint-churchland.git
```
after replacing YOUR_USERNAME with your GitHub username.

### Option 2 (Users)

If you simply want to access data stored in the database, but neither plan to make changes to nor stay updated with new versions of the pipeline, then you can simply download the [main repository](https://github.com/ZuckermanBrain/datajoint-churchland) and add the contents to your file path.


## Connect to the remote (U19) database server

From the MATLAB command window, enter the following commands:
```Matlab
>> setenv('DJ_HOST', 'HOST_ADDRESS')
>> setenv('DJ_USER', 'YOUR_UNI')
>> setenv('DJ_PASS', 'PASSWORD')
```
after replacing YOUR_UNI with your Columbia uni. You will also need to acquire the database password from the lab admin. 
    
Verify the connection status by entering
```Matlab
>> dj.conn()
```
If you get a message that displays a connection_id and various connection properties (e.g, host name, user), then you're connected!

For convenience, add the setenv commands to your startup.m file.