# Common Widgets

The `common` module is used to control overall application appearance. It contains literals such as:

* Color palette definitions
* Font size definitions
* Literals used to control appearance such as widths and animation durations

It also contains widgets directly derived from Kivy base classes that are customized for QuESt. More complex custom widgets such as those composed of many other widgets can be found in the `Proving Grounds`.

The `common` files can be found in:
```
/es_gui/resources/widgets/common.*
```

## Literals
The `common` module shall contain these "static" values (literals) to make the GUI consistent in behavior and appearance.

### Animation durations
Animation durations are defined in the .py file with all caps variable names. They may sometimes also be defined in the .kv file as needed. An example usage of these literals is to make the animations in wizards across QuESt applications consistent.

### Palette
QuESt primary, secondary, and support colors are specified in hexadecimal in the .kv file using the `#set: <name> <value>` notation. These are the colors selected by the creative services consultants to be part of the QuESt brand. These colors are also specified in their RGB form as a list of tuplets in the .py file:

```python
PALETTE = [(primary RGB), (secondary RGB), (support1 RGB), ...]
```

This list is for sampling the colors in .py code.

### Font sizes
Font sizes are specified in the .kv file using the `#set` notation:

```
#:set default_font sp(20)
#:set stnd_font sp(22)
#:set large_font sp(30)
#:set huge_font sp(40)
```

Font sizes in other .kv files are defined using these variable/aliases. This allows us to modify the font sizes specified by these names at will as needed.

## Overriding base widget behavior
In the `common.kv` file, certain properties of the Kivy base `widget` class are overridden:

```
<Widget>:
    font_size: default_font
    font_name: 'Exo 2'
```

This is done to adjust the default behavior of all widgets (all widgets are derived from this base class). For example, this allows us to adjust the font size and face of widgets such as the action buttons in the ActionBar or items in a Spinner without explicitly defining them. 

The Kivy base `TextInput` class is also adjusted:

```
<TextInput>:
    on_focused: self.focused and clock.Clock.schedule_once(lambda dt: self.select_all())
```

This is so that the contents of a text input field are selected when the widget becomes focused (i.e., when you click on it).

## Recycle Views
Recycle views are an important widget for displaying (potentially large) sets of data. They are mostly commonly used in QuESt to display a list of choices from which the user selects one or many. The Kivy Recycle View widget implements the model-view-controller pattern; each of these must be specified when using a recycle view.

### Implementing
<a id="recycle_views_implementing"></a>
We use a derived recycle view class called MyRecycleView to customize appearance and behavior. This class is defined in the `common.*` files. An example usage of this widget in a .kv file is as follows:

```
MyRecycleView:
    id: building_rv
    viewclass: 'BuildingRVEntry'
    size_hint_y: 0.8

    SelectableRecycleBoxLayout:
        multiselect: False
        touch_multiselect: False
```

The recycle view takes the appearance of its child which is the SelectableRecycleBoxLayout in this case. This is essentially a BoxLayout widget with some behavior classes mixed in to achieve the functionality of a (multi-)select list. Inserting a MyRecycleView in a widget hierarchy acts as one might expect; it's equivalent to inserting a BoxLayout. To allow multiple selections, specify the `multiselect` and `touch_multiselect` properties as True.

The key for using these recycle views is specifying a unique view class defined in the `viewclass` property of the MyRecycleView object. We use a custom class called `RecycleViewRow` which is derived from a BoxLayout as well as RecycleDataViewBehavior:

```python
class RecycleViewRow(RecycleDataViewBehavior, BoxLayout):
```

The view class is the representation of each unit of data in the recycle view; in our case, it is represented in a BoxLayout with a label.

In the above example, the view class is specified as "BuildingRVEntry". This class is derived from the `RecycleViewRow` as follows:

```python
class BuildingRVEntry(RecycleViewRow):
    host_screen = None

    def apply_selection(self, rv, index, is_selected):
        """Respond to the selection of items in the view."""
        super(BuildingRVEntry, self).apply_selection(rv, index, is_selected)

        if is_selected:
            self.host_screen.building_selected = rv.data[self.index]
```

The reason for having a unique view class for each recycle view is to enable interactions between the recycle view and another object. In many implementations, we use the concept of a `host_screen`, which is the Screen widget that "hosts" the recycle view (the Screen is the *n*th generation parent [with respect to widget hierarchy, not inheritance] of the recycle view). The Screen keeps track of the input/selections on it through, e.g., Kivy object properties, which can be reported to other objects. The `host_screen` is specified as a class property of this view class.

The `apply_selection()` class method is called when views are selected/deselected in the recycle view. If the specific view (row) is selected (`is_selected == True` for the instance), the instance can report to its host as in the above example. In this example, the host's `building_selected` property is assigned as the data represented by this row:

```python
self.host_screen.building_selected = rv.data[self.index]
```

It is through this mechanism that the selection(s) from the recycle view are communicated to other objects. Since class properties are shared among all instances of a class, a unique class for each recycle view view class needs to be created. For example, some screens have multiple recycle views on them; the view class for each of these recycle views may share the same `host_screen` but implement the `apply_selection` differently.