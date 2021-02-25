[Getting Started](https://github.com/ZuckermanBrain/datajoint-churchland/wiki/Getting-Started-(Python)) describes how to setup an env file (`.env`) containing your database credentials. This page describes two other ways to use env files.

## Multiple env files

What if you want to store and switch between multiple configuration files, for example, one for the production installation and another for the development installation? This is where `env/` and `.env.*` come into play. Create `env/` as a subdirectory under datajoint-churchland and add two files: `.env.development` and `.env.production`, each containing the three lines that set the primary configuration parameters (DJ_HOST, DJ_USER, DJ_PASS). Your directory should now look something like this: 

```console
├── datajoint-churchland/
│   ├── churchland_pipeline_python/
│   │   ├── __init__.py
│   ├── env/
│   │   ├── .env.development
│   │   ├── .env.production
│   ├── .env
│   ├── .env_template
│   ├── .gitignore
```

So, `.env` has your "active" credentials that will be read and loaded by `__init__` when you connect to the database. The `env/` directory and its contents are simply used for reference and will be ignored by git. Now what you can do is use a function (e.g., python's built-in `shutil.copy()`) to overwrite `.env` with any of the files in `env/`. This can be particularly useful when you need to coordinate env files across multiple packages. For example, I work with three repositories that look like this:

```console
├── datajoint-churchland/
│   ├── churchland_pipeline_python/
│   │   ├── __init__.py
│   ├── env/
│   ├── .env
├── datajoint-pacman/
│   ├── pacman_pipeline_python/
│   │   ├── __init__.py
│   ├── env/
│   ├── .env
├── datajoint-njm2149/
│   ├── njm2149_pipeline_python/
│   │   ├── pacman/
│   │   |   ├── __init__.py
│   │   ├── utilities/
│   │   |   ├── __init__.py
│   │   |   ├── myutils.py
│   ├── env/
│   ├── .env
```

The three `env/` directories and `.env` files are all the same across the packages, as are the `__init__` files under churchland_pipeline_python, pacman_pipeline_python, and njm2149_pipeline_python/pacman. The module `myutils.py` contains a method called `swap_env`, defined below, which synchronously updates the `.env` files across any or all of the packages.

```python
# myutils.py

import os, shutil

def swap_env(env_extension: str, dj_project_name: List[str]=None):

    if not dj_project_name:
        dj_project_name = ['churchland', 'pacman', 'njm2149']

    for project in dj_project_name:
        dj_project_path = os.path.join(os.path.dirname(__file__), '..', '..', '..', 'datajoint-' + project)
        env_file_path = os.path.join(dj_project_path, 'env', '.env.' + env_extension)
        assert os.path.exists(env_file_path), 'Environment file {} does not exist'.format(env_file_path)
        shutil.copy(env_file_path, os.path.join(dj_project_path, '.env'))
``` 

For example, executing `myutils.swap_env('production')` overwrites each `.env` file with the contents of `.env.production`, containing the credentials for the production instance.

## Creating isolated pipelines

Consider a schema defined as follows:
```python
# example.py

import datajoint as dj

schema = dj.schema('churchland_analyses_example_schema')

@schema
class Example(dj.Manual):
    definition = """
    # An example table
    example_id: int unsigned # entry ID
    ---
    example_data: longblob # entry data values (e.g., a numeric array)
    """
```

The contents of the `Example` table will be identical for any user that imports `example.py` while connected to one of the two U19 DataJoint instances. What if you want to modify the functionality of `Example` -- for example, by adding or deleting attributes? Changing the table definition requires dropping the table, which will also drop any table that depends on it and delete all of their entries (see: [Table Definition](https://docs.datajoint.io/matlab/definition/03-Table-Definition.html)). This, of course, could seriously disrupt the workflow of another user who also works with the `Example` table.

One way around this is to change the line where the schema is defined to the following:

```python
schema = dj.schema(<YOUR_UNI> + '_' + 'churchland_common_example_schema')
```

If YOUR_UNI is "uni1234", when you re-import `example.py`, it will create a new schema called `uni1234_churchland_analyses_example_schema` with an empty `Example` table. Now, _assuming you have similarly modified the names of all schemas with tables that depend on `Example`_, when you drop `Example`, it will delete the data associated with _your_ `uni1234_churchland_analyses_example_schema`, not `churchland_analyses_example_schema`. This means the workflow of the other user will not be disrupted.

In order to flexibly update all schema names at the same time, you should first define each schema not as above, but as described in [Getting Started](https://github.com/ZuckermanBrain/datajoint-churchland/wiki/Getting-Started-(Python)):

```python
schema = dj.schema(dj.config.get('database.prefix') + '<SCHEMA_NAME>')
```

By default (in the `__init__` file), the database prefix is an empty string. To change this, add the following line to an env file:

```
MODE="<YOUR_UNI>"
```

Now, when each module is loaded, its schema will be named `<YOUR_UNI>_<SCHEMA_NAME>` and you can freely add/delete/drop tables without interfering with other users. Note that you don't have to use your uni as the prefix -- it can be whatever you want. You just want it to be unique enough that another user is unlikely to use the same prefix. 

**A caveat**: this process only applies for the development instance. That is, MODE will be ignored if you are connecting to the production instance. This is to prevent the production instance from becoming cluttered with many duplicate schemas and because this process is intrinsically geared towards development, whereas the production instance is intended for tested pipelines.

Finally, to facilitate switching between the production, development, and an isolated development instance, you could add to your `env/` directory (or directories) a file called `.env.development.iso` that has the development credentials but with your uni set as the MODE/prefix. Using the utility defined above, you could switch to this isolated database by executing `myutils.swap_env('development.iso')`