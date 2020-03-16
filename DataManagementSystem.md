# Data Management System (DMS)


The ValuationDMS class is subclassed from the DataManagementSystem class. The purpose of these classes is to cache NumPy arrays in memory to reduce unnecessary repeated loading, parsing, and processing of data files. Essentially, it is like a librarian that the app goes through to access the data it needs to create an Optimizer instance. It works by associating NumPy arrays with lookup keys in a nested dictionary.

## Features

The DMS is designed with the idea of allocating a specified amount of memory to reserve for keeping processed NumPy arrays available for retrieval. Because loading large csv/Excel files and parsing them takes onerous amounts of time while the desired data is often fractions of a percent in size, the idea was to keep the desired data in memory should it be required again. For example, if you want to perform a sensitivity study on how the maximum state of charge of the energy storage device affects the net revenue generated in a single month, you are going to use the same exact data for each optimization run, just different model parameters. Therefore, the overhead of repeatedly loading from csv files can be completely avoided if the processed data is preserved.

The DMS stores data in an OrderedDict, a Python data type that is a dictionary in which the order of insertion is known.

### Memory management

When initialized, the DMS has a `max_memory` attribute. Any time a data entry is added to the DMS, the total amount of memory that the DMS occupies is estimated, using the `nbytes` attribute of NumPy arrays. It is possible to reassign a value to `max_memory` if desired.

NOTE: The dictionary overhead is not accounted for when computing memory consumption.

If adding a new entry exceeds this amount, the DMS will purge data by "popping" it from the OrderedDict.

### Temporal locality

Like a cache, the DMS is managed using the principle of temporal locality. Whenever data is added or retrieved, it is sent to the bottom of the pile. This means the data that has not been created or accessed in the longest time is at the top of the pile, next to be popped when a purge occurs.

### Accessing data

Data is accessed through a class method, `get_data`, that takes keys as positional arguments. Data is stored in nested OrderedDict objects. For example, if `dms` is an instance of the DataManagementSystem class,

```python
dms.get_data('08 2016.xlsx', 'hazle')
```

is functionally equivalent to:

```python
dms.data['08 2016.xlsx']['hazle'] # <1>
```
<1> `data` is an attribute of the instance and refers to the OrderedDict that it manages

Using `get_data`, rather than directly accessing the OrderedDict, ensures that the management functionality of the class is utilized.


## Limitations
A limitation of the design of the DMS is that it currently only supports a nested dictionary of depth=2. In other words, only two keys may be provided. Providing more keys does not raise any exceptions, but will not have the desired behavior.

One way around this limitation is to use dictionaries instead of NumPy arrays as the stored data. For example, `get_pjm_reg_price_data` uses two keys, `fname4` and `month`. However, the value at this location is a dictionary: `{'RegUp': RUP, 'RegDown': RDW}`. If the end user of this function knows that, it can accommodate.

```python
def get_pjm_reg_price_data(self, *args):
    print('>> PJM regulation prices:')
    try:
        # attempt to access data if it is already loaded
        RegCCP = self.get_data(*args+('RegCCP',)) # <1>
        RegPCP = self.get_data(*args+('RegPCP',))
        print('Data located in DMS, retrieving...')
    except KeyError:
        # load the data and add it to the DMS
        print('Data not yet in DMS, loading...')
        RegCCP, RegPCP = read_pjm_reg_price(*args)
        self.add_data({'RegCCP': RegCCP, 'RegPCP': RegPCP}, *args)
    finally:
        return RegCCP, RegPCP
```
<1> The call `self.get_data(*args)` in this case would not return anything because the DMS checks if the keys provided to it return an object of type `numpy.ndarray`. By adding the additional keys to the `args` tuple (e.g., RegCCP), enough keys are provided so that the appropriate object type can be retrieved. Thus, this particular

Another method to work around this limitation is to combine the keys into identifiers that can be unpacked or manipulated by another function. For example, MISO data is saved in daily files but we load data by the month. So using a filename as an identifier will not suffice. Instead, we use a filename prefix common to the daily files as the primary key.

NOTE: The convention of using "fname" as the root key when accessing the DMS is from the fact that many data sources were organized into separate files by data type. For example, a single file would have the hourly day-ahead LMP for all pricing nodes; a natural identifier would be the filename with a secondary key as the node name.

```python
def get_miso_data(self, year, month, node_name):
    path = self.home_path + 'MISO/'

    if not isinstance(month, int):
        print('>> Warning: Month provided is not an int. Attempting to type cast...')
        month = int(month)
        print('Success!')

    fname1 = path + "LMP/" + str(year) + "/DA/" + str(year) + str(month).zfill(2) # <1>
    fname2 = path + "MCP/" + str(year) + "/DA/" + str(year) + str(month).zfill(2)

    lmp_da = self.get_miso_lmp_data(fname1, node_name) # <2>
    RegMCP = self.get_miso_reg_data(fname2) # <3>

    return lmp_da, RegMCP
```

<1> Although the local variables `fname1` and `fname2` are named for filenames, they don't point to files but serve as filename "prefixes" in this case. In the `utilities.read_miso_da_lmp` function, we construct the rest of the filename for the daily files using those prefixes.
<2> This filename prefix is passed along with the `node_name` as the secondary key.
<3> Regulation prices are universal here and given by daily files, so only one key is provided.

```python
def read_miso_da_lmp(fname, node_name):
    # parse fname for month and year values
    month = int(fname[-2:])
    year = int(fname[-6:-2])

    nday = {1: 31, 2: 28, 3: 31, 4: 30, 5: 31, 6: 30, 7: 31, 8: 31, 9: 30, 10: 31, 11: 30, 12: 31}
    if year%4 == 0:
        nday[2] = 29

    LMP = np.empty([0])

    for day in range(1, nday[month]+1):
        if (year <= 2014) or (year == 2015 and month <= 2):
            fname_ = fname + str(day).zfill(2) + "_da_lmp.csv" # <1>
        else:
            fname_ = fname + str(day).zfill(2) + "_da_exante_lmp.csv"
```

<1> The `fname` positional argument is the prefix constructed in `get_miso_data`. Using it, the rest of the filename for each of the daily files is constructed and the resulting filename is given to a csv reader function.

## Adding new ISO/markets

New methods must be added for each ISO/market. They will be used by functions that require data to interact with the DMS. These class methods fall under two categories:

1. `get_[iso]_data` ("Type 1" method)

2. `get_[iso]_[data-type]` ("Type 2" method)

The method names are completely arbitrary but the methods fulfill certain roles. One method of Type 1 is needed for each ISO/market. It manages the calling of the Type 2 methods. I will use `get_pjm_data` as an example.

=== Type 1 example: `get_pjm_data`

```python
def get_pjm_data(self, year, month, node_name): # <1>
    path = self.home_path + 'PJM/'

    if not isinstance(month, int): # <2>
        print('>> Warning: Month provided is not an int. Attempting to type cast...')
        month = int(month)
        print('Success!')

    fname1 = path + str(year) + str(month).zfill(2) + '-da.csv' # <3>
    fname2 = path + str(month).zfill(2) + ' ' + str(year) + '.xlsx'

    fname3 = path + 'emkt-historical-regulation-market-data-' + str(year) + '.xls'
    fname4 = path + 'historical-ancillary-service-data-' + str(year) + '.xls'

    RegCCP, RegPCP = self.get_pjm_reg_price_data(fname4, month) # <4>
    MR, RA, RD = self.get_pjm_mileage_data(fname3, month)
    lmp_da = self.get_pjm_lmp_data(fname1, node_name)
    RUP, RDW = self.get_pjm_reg_signal_data(fname2)

    return lmp_da, RUP, RDW, MR, RA, RD, RegCCP, RegPCP # <5>
```

<1> `get_pjm_data` takes three positional arguments: `year`, `month`, `node_name`. These three identifiers are sufficient for describing all the necessary data.
<2> Typecasts the month argument to make sure it is of type int. This is because the consequential data-loading functions require that type.
<3> Constructs the filenames corresponding to each dataset type using the input arguments.
<4> Calls four more class methods to access all the data for PJM model formulations. These all have different identifier structures.
<5> The return variables of `get_pjm_data` are all NumPy arrays as is convention for the output from the DMS.

The app would use `get_pjm_data` as follows:

```python
# valuationDMS_instance is an instance of ValuationDMS created by the LoadDataScreen
lmp_da, RUP, RDW, MR, RA, RD, RegCCP, RegPCP = valuationDMS_instance.get_pjm_data(year, month, node_name) # <1>
# from here, it would use those return variables to populate an Optimizer instance
op = Optimizer()
op.lmp = lmp_da # <2>
...
```
> Call the "get" method for the DMS with the appropriate identifiers. Obtain NumPy arrays.
> Use these arrays as Optimizer properties.

=== Type 2 example: `get_pjm_lmp_data`

Now let's look at the Type 2 methods called by `get_pjm_data`, using `get_pjm_lmp_data` as an example.

```python
def get_pjm_lmp_data(self, *args): # <1>
    print('>> PJM DA-LMP:')
    try:
        # attempt to access data if it is already loaded
        lmp_da = self.get_data(*args) # <2>
        print('Data located in DMS, retrieving...')
    except KeyError:
        # load the data and add it to the DMS
        print('Data not yet in DMS, loading...')
        lmp_da = read_pjm_da_lmp(*args) # <3>
        self.add_data(lmp_da, *args) # <4>
    finally:
        return lmp_da # <5>
```
<1> Two positional arguments were provided in the function call, but `get_pjm_lmp_data` takes `*args`.
<2> The method tries to locate the requested data using `get_data`, passing `*args` as identifiers. `get_data` is inherited from the DataManagementSystem class.
<3> A KeyError indicates incorrect identifiers or that no data was found. The utility function for reading the data from, e.g., an Excel Workbook is called to retrieve the data.
<4> Once the data is loaded and processed into a NumPy array, it is saved to the DMS using the same identifier provided in `*args`.
<5> Regardless if the data was located in the DMS or loaded on the fly, the requested data is returned.

TIP: The `*args` Python notation in the function call definition lets the function take any number of positional arguments. Within the function scope, `args` then becomes an iterable (a tuple) that can be freely referred to. For example, `args[0]` would be the first positional argument provided to `get_pjm_lmp_data`, a variable called `fname1` in this case. `args[1]` would be `node_name`.

The `get_data` method, inherited from the `DataManagementSystem` class, takes a number of positional arguments and uses them as keys to access the underlying nested dictionary where the Numpy arrays reside. For example, if `D` is the nested dictionary and `arg0` and `arg1` are the keys provided, then `D[arg0]` returns a dictionary (let's call it `E`) and `D[arg0][arg1]`, or `E[arg1]`, returns a Numpy array. In other words, `self.get_data(*args)` where `args = (arg0, arg1)` attempts to access `D[arg0][arg1]`.

The `*args` notation within the body of a function definition is referred to as unpacking, as in unpacking a tuple. This is often used for creating positional arguments in a subsequent function call. For example, if `args = (arg0, arg1, arg2)`, and you call `self.get_data(*args)`, then instead of doing the call:

```python
self.get_data((arg0, arg1, arg2))  # one argument: a length-3 tuple
```

you are doing:

```python
self.get_data(arg0, arg1, arg2)  # three arguments
```