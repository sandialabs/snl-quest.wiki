# QuESt Data Manager

QuESt Data Manager is an application in the QuESt suite for acquiring data from open sources on the internet for use in other QuESt applications. The application contains a separate tool and UI for each data type.

The files for this application may be found in `/es_gui/apps/data_manager/`. 

## Data Manager Home
Each data acquisition tool is hosted by a Screen under management by the global QuESt Screen Manager. Each tool may implement its own screen manager as needed.

The home screen for this application changes the navigation bar. A button for each data acquisition tool is displayed.

## ISO/RTO Market and Operations
This tool is for downloading market and operations data from ISO/RTO market data portals. While a lot more data is available from these sources, QuESt Data Manager only focuses on data actually used in other QuESt applications. The UI is designed accordingly.

### Implementation
This tool is implemented as a TabbedPanel where each TabbedPanelItem contains a BoxLayout specific to a single ISO/RTO. The widget hierarchy can roughly be described as:

```
DataManagerRTOMOdataScreen:

    BoxLayout:

        [...]

        BoxLayout:

            DataManagerMarketTabbledPanel:

                TabbedPanelItem:

                    DataManagerPanelSPP:

                        [...]
                    
                TabbedPanelItem:

                    DataManagerPanelPJM:

                        [...]
                
                [...]
    
    [...]
```

Each panel layout is implemented differently but are designed similarly. The key design elements are:

1. A column-oriented GridLayout to house choice selection elements. The design implies going from left to right to make selections. The number of columns depends on the number of categories of selection.
   1. A column for entering credentials, if necessary. (e.g., API key or login/password)
   2. A column for selecting the range of time for which to download data. Usually this is a range of months but it may be a range of years. Although some data portals provide sub-monthly quanta of data, the UI shall specify a granularity of months to match the time horizons of optimization.
   3. A column for specifying LMP (pricing) nodes. This can vary based on the data portal. Some portals let you specify nodes by ID. Some let you specify by some category. Depending on how the QuESt API implements downloading functions, the UI elements can vary. For example, if the function supports node IDs, a text input field can be used to accept an ID. If categories are supported, checkboxes can be used to select among those categories.
2. Optionally, some space may be allocated for instructions/notes. For example, because of the access frequency limitations of the CAISO API, we felt it was necessary to warn the users.
3. An output log (read-only TextInput). This is for communicating warnings, errors, and other messages to the user who may not be watching the terminal/command prompt log messages. 
4. A progress bar. This is not measured by progress in terms of bits (or size) but by quantities of files. 
5. Download button. For executing a download order based on UI selections.
6. Cancel button. For canceling a download order.

Each panel is implemented as a separate BoxLayout-derived widget with the following class methods:

* `on_n_active_threads()`: This observer method watches the `n_active_threads` class property. It is mainly to trigger action when the downloading threads are all finished or canceled and to report success, failure, or cancellation. It is also to reset the UI (e.g., re-enable the "download" button and disable the "cancel" button).
* `update_output_log()`: Update the text in the output log.
* `increment_progress_bar()`: Increase the value of the progress bar.
* `_validate_inputs()`: To be called by `get_inputs()`. Validates the selections in the UI and raises an InputError if anything is amiss.
* `get_inputs()`: Returns the selections from the UI if they pass validation.
* `execute_downloads()`: Executes the download order. Retrieves selections from the UI if they pass validation; otherwise, handles any exceptions from validation and messages the user. Distributes the download requests across threads by creating batches with the module-level `batch_splitter()` function. Spawns a new thread for each batch, calls the relevant downloader function for each, and starts the thread.

### Batch splitter
This module-level function is for splitting workloads evenly by dividing a range of months or years evenly. This is implemented by:

1. Convert the time range into a queue of individual months or years.
2. Compute the batch size by dividing the number of queue objects by the maximum number of threads to spawn (by default equal to 4).
3. Create a batch by popping from the queue with chunks equal to the batch size computed in the previous step. Repeat until the queue is depleted.
4. Returning a list of batches.

This list of batches is then used to create new threads with different workloads.

### Notes
Because each panel has its own UI elements and because all downloading functions are spawned in a new thread, the GUI is not blocked while download(s) are in progress. (The GUI needs the main thread to update.) In theory, downloads can simultaneously occur across the different panels. The user can leave the tool or application and the downloads will continue.

Because each of the classes are designed specifically for each ISO/RTO, they somewhat violate the MVC design pattern of QuESt. 

A shortcut settings button is included on the DataManagerRTOMOdataScreen screen. It is functionally identical to the "settings" button in the navigation bar and is only there for convenience.

## Commercial/Residential Load
This tool is for downloading the building load profiles from OpenEI. They are hosted in directory structures which drive the GUI design in QuESt Data Manager.

### Implementation
Upon selecting the load profile tool, a screen for selecting "commercial" or "residential" is shown. Each of these selections will take you to a different screen (which are also managed by the global screen manager).

Both "commercial" and "residential" tools are designed identically. The selections are driven using a GridLayout with three columns. The directory structure for the data on OpenEI for each can roughly be described as:
```
root (commercial/residential) -> <category 1> -> <category 2> -> <category 3> (end)
```
For commercial building data, this is:
```
root -> state -> locale/measurement location -> building type
```
For residential building data, this is:
```
root -> loading (base/low/high) -> state -> locale/measurement location
```

Each of the three categories are selected in a RecycleView populating each column. 

Upon entering the screen, a downloader function is called to query the data directory root from the online source. When successful, the first RecycleView is populated. When a selection is made, the data directory is queried to populate the second RecycleView. Likewise, this repeats for the final selection.

When the "save" button is pressed, the screen's `save_load_data()` method is called. This function validates the input selections then downloads the data using the appropriate downloader function.

### Notes
Per usual, a view class for the RecycleView needs to be subclassed from the `es_gui.resources.widgets.common.RecycleViewRow`. 

#### Example
For the building type RecycleView in the commercial building profile selector, a RecycleViewRow subclass is created for it:

```python
class BuildingRVEntry(RecycleViewRow):
    host_screen = None

    def apply_selection(self, rv, index, is_selected):
        """Respond to the selection of items in the view."""
        super(BuildingRVEntry, self).apply_selection(rv, index, is_selected)

        if is_selected:
            self.host_screen.building_selected = rv.data[self.index]
```

The `host_screen` class property is for a reference to the screen that is "hosting" it. This reference is used in the `apply_selection()` class method to change the `host_screen`'s class property (`building_selected`) based on the selection made in the building RecycleView.

From the commercial building profile screen:

```python
class DataManagerCommercialLoadScreen(Screen):
    """"""
    connection_error_occurred = BooleanProperty(False)
    df_locations = pd.DataFrame()
    state_selected = StringProperty('')
    location_selected = DictProperty()
    building_selected = DictProperty()

    def __init__(self, **kwargs):
        super(DataManagerCommercialLoadScreen, self).__init__(**kwargs)

        StateRVEntry.host_screen = self
        LocationRVEntry.host_screen = self
        BuildingRVEntry.host_screen = self
```

In the constructor, it sets itself as the `host_screen` class property of each RecycleViewRow child that it hosts.

In the KV file, the RecycleViewRow subclass is set as the `viewclass` for the RecycleView:

```
MyRecycleView:
    id: building_rv
    viewclass: 'BuildingRVEntry'
    size_hint_y: 0.8

    SelectableRecycleBoxLayout:
        multiselect: False
        touch_multiselect: False
```

So while the MyRecycleView object used is an instance of a class that is used everywhere, the `viewclass` is unique for each RecycleView instance. The reason for this is because we use class properties to facilitate interaction between the RecycleViewRow and the `host_screen`. (Remember: class properties are shared among all instances of a class.)

## Utility Rate Structures

## Photovoltaic power