## 1. Create a virtual environment

Create and activate an Anaconda environment (e.g., called "datajoint") with python 3.8 by launching the terminal and entering
```console
$ conda create -n datajoint python=3.8
$ conda activate datajoint
```

## 2. Install pipeline files

### Option 1 (Users)

If you simply want to access data stored in the database, but neither plan to make changes to nor stay updated with new versions of the pipeline, then you can simply install the [ZuckermanBrain repository](https://github.com/ZuckermanBrain/datajoint-churchland) locally directly from git. From the terminal, navigate to the directory where you want to store the pipeline files, then enter
```console
$ python -m pip install git+https://github.com/ZuckermanBrain/datajoint-churchland.git
```

### Option 2 (Contributors)

You can download the pipeline files and stay up to date with new releases using git. For this, all you will need is a personal GitHub account. Then do the following:

* _Fork the main repo._ Sign in to your GitHub account, navigate to the [ZuckermanBrain repository](https://github.com/ZuckermanBrain/datajoint-churchland), and click `fork` in the top-right corner of the page.

* _Clone your fork._ On your local machine, launch a terminal session, navigate to the directory where you want to store the pipeline files, then enter
    ```console
    $ git clone https://github.com/YOUR_USERNAME/datajoint-churchland.git
    ```
    after replacing YOUR_USERNAME with your GitHub username.

* _Install an editable copy of the pipeline_. From within a jupyter notebook, run
    ```python
    !{sys.executable} -m pip install -e PATH/TO/datajoint-churchland
    ```

## 3. Setup environment variables

To connect to the DataJoint database, you will need to provide a set of configuration credentials, including the database host address, your username and password. There are three ways DataJoint can automatically set these parameters:

1. An env file (`.env`)
2. A local configuration file (valid only for the local working directory)
3. A global configuration file (valid for all projects)

The priority of each option is as ordered (i.e., if an env file is available, DataJoint will use that; otherwise, it will try to use a local configuration file; finally, it will search for a global config file). Using a local or global config file is the easiest option, but the least flexible. To do so, you will need to manually enter your credentials then export to a file (detailed instructions here: [Install and Connect](https://docs.datajoint.io/python/setup/01-Install-and-Connect.html)). By creating a local/global config file, you will not need to manually re-enter your credentials every time you re-connect to the database. However, if you need to switch between the development or production instances, then you will need to manually update the configuration parameters and export a new file. (Again, see the [U19 Documentation](https://confluence.columbia.edu/confluence/display/zmbbi/Datajoint) for more information about the development and production instances.)

To more flexibly handle multiple configuration files, we can use env files. This option isn't particularly complicated, but requires a bit more understanding of the directory structure and how the env file actually gets loaded. Note that your freshly cloned copy of the repository should look something like this:

```console
├── datajoint-churchland/
│   ├── churchland_pipeline_python/
│   │   ├── __init__.py
│   │   ├── acquisition.py
│   │   ├── ...
│   ├── .env_template
│   ├── .gitignore
```

In general, when you import any module(s) from a python package, the `__init__` file is executed first. We leverage this by using [python-dotenv](https://pypi.org/project/python-dotenv/) in the `__init__` file to try to load the configuration parameters from an env file. We use the `find_dotenv` module, which will search the directory tree for a file called `.env` that either exists in the current directory (i.e., inside churchland_pipeline_python) or any of its parent directories. Note that `find_dotenv` only searches "up" the tree -- it will not look inside any directories in datajoint-churchland. It is also important to note that it is not recommended to synchronize files containing sensitive information, such as database credentials, to GitHub. For this reason, we include `.env` and `.env.*` as well the subdirectory `env/` in the `.gitignore` file. Git will ignore these files (including the contents of `env/`) when you push to your remote repository. (The reasons for including `.env.*` and `env/` in `.gitignore` are described in [Advanced Environment Variables (Python)](https://github.com/ZuckermanBrain/datajoint-churchland/wiki/Advanced-Environment-Variables-(Python))).

So, with all of that said, the very first thing to do is to copy the file `.env_template` (which, note, is not included in `.gitignore`, so should not be altered or updated with your personal configuration parameters) and rename it as `.env`. Then, open the file in your favorite text editor and update the lines
```
DJ_HOST="HOST_ADDRESS"
DJ_USER="USERNAME"
DJ_PASS="PASSWORD"
```
by replacing HOST_ADDRESS, USERNAME and PASSWORD with the database address, your username and password (acquire from the lab admin). 

## 4. Query the database

You can import a schema with
```python
from churchland_pipeline_python import PACKAGE_NAME
```
where PACKAGE_NAME is the name of the sub-directory under churchland_pipeline_python. You can also replace PACKAGE_NAME with `*` to import all schemas.

To query a table, use
```python
PACKAGE_NAME.TABLE_NAME()
```

As a concrete example, try
```python
from churchland_pipeline_python import lab
lab.Monkey()
```

For more instructions on querying and manipulating tables, see the [DataJoint Python documentation](https://docs.datajoint.io/python/).

## 5. Creating new schemas

A schema is a module containing a collection of related tables/classes/methods. To create a new schema, make a new `.py` file with the following structure:

```python
import datajoint as dj

schema = dj.schema(dj.config.get('database.prefix') + '<SCHEMA_NAME>')

@schema
class Example(dj.Manual):
    definition = """
    # An example table
    example_id: int unsigned # entry ID
    ---
    example_data: longblob # entry data values (e.g., a numeric array)
    """
```

See the documentation on [Creating Tables](https://docs.datajoint.io/python/definition/02-Creating-Tables.html) for more details on table definitions.

The U19 DataJoint _production_ instance enforces strict naming conventions for SCHEMA_NAME. It needs to start with one of three prefixes:
1. churchland_common
2. churchland_analyses
3. <YOUR_UNI>

Each prefix determines the permissions for different users (see the [U19 Documentation](https://confluence.columbia.edu/confluence/display/zmbbi/Datajoint) for details). Though these naming conventions are only enforced for the production instance, you may as well follow them in general to facilitate easily switching between instances.

Note that the contents of a database schema are separate across the production and development instances, but otherwise shared by all users. This means that, for example, all users will see the same table and contents when executing `lab.Monkey()` (as described above) on the production instance. What if you would like to develop a shared schema (e.g., for a particular task/rig) without interfering with other users? Altering the SCHEMA_NAME will create a new database schema with the same tables but whose entries are separate from the tables in the original schema. This is the reason for prepending `dj.config.get('database.prefix')` to the SCHEMA_NAME. The database prefix is a configuration parameter that can be added to an env file to create a parallel copy of a particular schema that is isolated from the original schema and other users. This process is described in more detail in [Advanced Environment Variables (Python)](https://github.com/ZuckermanBrain/datajoint-churchland/wiki/Advanced-Environment-Variables-(Python)).

Finally, see: [Working with schemas and their modules](https://docs.datajoint.io/python/existing/5-Loading-Classes.html#working-with-schemas-and-their-modules) for instructions on listing all schemas, drawing dependency diagrams and more.