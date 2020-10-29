## 1. Create a virtual environment

To create and activate an Anaconda environment (e.g., called "datajoint"), launch the terminal and enter
```console
$ conda create -n datajoint python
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
    !{sys.executable} -m pip install PATH/TO/datajoint-churchland
    ```

## 3. Setup environment variables

Copy the file `.env_template` and rename it as `.env`. Then, open the file in your favorite text editor and update the lines
```
DJ_HOST="HOST_ADDRESS"
DJ_USER="YOUR_UNI"
DJ_PASS="PASSWORD"
```
by replacing HOST_ADDRESS and PASSWORD with the database address and password (acquire from the lab admin) and YOUR_UNI with your Columbia uni. This environment file specifies the credentials. You can move this file to an /env directory under datajoint-churchland. Git will ignore these files.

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

