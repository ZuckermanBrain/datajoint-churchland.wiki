## 1. Install DataJoint

Download the mltbx file from the [DataJoint MATLAB repository](https://github.com/datajoint/datajoint-matlab/releases/tag/v3.3.2) then execute the file. 

The dependencies will be installed via prompt in the command window the first time you run DJ.

## 2. Install pipeline files

### Option 1 (Users)

If you simply want to access data stored in the database, but neither plan to make changes to nor stay updated with new versions of the pipeline, then you can simply download the [ZuckermanBrain repository](https://github.com/ZuckermanBrain/datajoint-churchland) and add the directory to your MATLAB path.

### Option 2 (Contributors)

You can download the pipeline files and stay up to date with new releases using git. For this, all you will need is a personal GitHub account. Then do the following:

* _Fork the main repo._ Sign in to your GitHub account, navigate to the [ZuckermanBrain repository](https://github.com/ZuckermanBrain/datajoint-churchland), and click `fork` in the top-right corner of the page.

* _Clone your fork._ On your local machine, launch a terminal session, navigate to the directory where you want to store the pipeline files, then enter
    ```console
    $ git clone https://github.com/YOUR_USERNAME/datajoint-churchland.git
    ```
    after replacing YOUR_USERNAME with your GitHub username. Then add the cloned directory to your MATLAB path.

## 3. Connect to the remote (U19) database server

From the MATLAB command window, enter the following commands:
```Matlab
>> setenv('DJ_HOST', 'HOST_ADDRESS')
>> setenv('DJ_USER', 'YOUR_UNI')
>> setenv('DJ_PASS', 'PASSWORD')
```
after replacing HOST_ADDRESS and PASSWORD with the database address and password (acquire from the lab admin) and YOUR_UNI with your Columbia uni.
    
Verify the connection status by entering
```Matlab
>> dj.conn()
```
If you get a message that displays a connection_id and various connection properties (e.g, host name, user), then you're connected!

For convenience, add the `setenv` commands to your startup.m file.

## 4. Query the database

In the command window, enter
```Matlab
>> schema = PACKAGE_NAME.getSchema
```
where PACKAGE_NAME is the name of the directory under churchland_pipeline_matlab (prepended with a '+'). This will display all the tables in the schema. 
    
To query a table, use
```Matlab
>> schema.v.TABLE_NAME
```
Again, you can find a list of all tables by re-entering `schema` in the command window. 
    
You can replace `schema` with any variable name of your choosing. As a concrete example, try the following:
```Matlab
>> lab = lab.getSchema
>> lab.v.Monkey
```

For more instructions on querying and manipulating tables, see the [DataJoint MATLAB documentation](https://docs.datajoint.io/matlab/).