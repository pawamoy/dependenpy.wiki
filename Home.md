# Welcome to Dependenpy's documentation!

*dependenpy* is a Python package that helps you build a dependency matrix
of your project. You just give the list of packages that have to be scanned
and *dependenpy* automatically parses all the code to build dependencies
between modules, based on `from ... import ...` instructions.
You can then output and use content as JSON or CSV.

> *dependenpy* **can not do** matrix computations. If this is what you need,
consider using libraries that are optimized for this. However, *dependenpy*
has built-ins methods that allow you to sort the matrix according to different
criteria.


## Why would you do that ?

Some projects need increased security for various reasons,
and visualizing the dependencies between the different modules of your project
can really help you refactor your code to reduce the sources of bugs and/or
security flaws.

# Usage

## Project structure

In your project, you have packages, each of them containing modules,
and potentially sub-modules. Example:

    core
        __init__.py
        utils.py
        models.py
    feature1
        __init__.py
        subfeatureA
            __init__.py
            main.py
    feature2
        __init__.py
        main.py
    security
        __init__.py
        utils.py

In this case we have modules of depth 1 (packages), modules of depth 2 (like
`core.__init__` or `core.models`), and modules of depth 3:
`feature1.subfeatureA.__init__` and `feature1.subfeatureA.main`.

Therefore, we consider the maximum depth of this project modules equal to 3.
The DependencyMatrix class of *dependenpy* builds one matrix for each depth,
starting from the maximum depth (here: 3), to the top (depth 1), by summing
the imports while ascending.


## Methods

You can then access each one of the built matrices with the `get_matrix(depth)`
method, knowing that depth **0** is equivalent to the **maximum depth**.


## Example

To instantiate, build and use/output your dependency matrix, a few steps:

- import the MatrixBuilder class
- set your list of packages
- instantiate a matrix with this list
- run its build methods
- use its attributes/methods to get content

```python
from dependenpy.utils import MatrixBuilder


# set the list of packages
my_packages = [
    'core',
    'feature1',
    'feature2',
    'security',
]


# create an object
my_dm = MatrixBuilder(my_packages)


# build the content progressively...
# (the order is important)
my_dm.build_modules()
print my_dm.modules

my_dm.build_imports()
print my_dm.imports

my_dm.build_matrices()
print my_dm.matrices
print dm.get_matrix(2)


# ... or all at once
my_dm.build()


# then output the content as JSON...
print dm.to_json()
print dm.get_matrix(0).to_json()

# ... or as CSV
print dm.get_matrix(1).to_csv()

# you can also directly write the CSV data into a file object
with open("matrix.csv", "w") as my_csv:
    dm.matrix_to_csv(1, my_csv)


# You can skip the assignation of the data builder object
# to keep only one autonomous Matrix instance:
my_matrix = MatrixBuilder(my_packages).build().get_matrix(2)
```
