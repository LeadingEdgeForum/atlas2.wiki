# User Manual
User manual is by no means complete, and can be found here.
Improve it if you can.


# Submaps
1. Select more than one node using the `Ctrl` key (`Option` on MacOs).
2. Use small arrows to form a new submap from the selected node.

[[https://github.com/cdaniel/atlas2/wiki/img/submaps1.gif]]


# Scenario Management
Scenario management is a vital part of the mapping process.
The tool happens to support it, too.

[[https://github.com/cdaniel/atlas2/wiki/img/scenariobar.png]]

Above your maps list, there are tabs, and a little `cog` menu.
One of the tabs has the lightning symbol ([[https://github.com/cdaniel/atlas2/wiki/img/scenariocurrent.png]]), which is used to highlight
that this particular scenario is considered to be the _active_ one.
'Active' means that it is what we consider to be 'now',
the description of an existing situation.


Using the `cog` menu, it is possible to clone or edit an existing,
active scenario (sometimes called 'variant');
[[https://github.com/cdaniel/atlas2/wiki/img/scenariomenu.png]]
The `edit` option is for changing name and description.

When a new scenario is created, all maps from an active variant are copied.
The future can be analysed only in the light of current situation.

It is possible to switch between scenarios by clicking on the scenario tabs.
On the image below, `Scenario I` is selected,
meaning that displayed maps belong to that scenario, and can be modified
independently from the parent.
[[https://github.com/cdaniel/atlas2/wiki/img/scenarioselection.png]]

When a map belonging to a scenario is opened, it has `Related` dropdown menu and a `Diff` toggle.
[[https://github.com/cdaniel/atlas2/wiki/img/scenariomapmenu.png]]

The `Related` menu shows map ancestor, siblings (alternate variants), and children.
You can switch between different variants at ease.
[[https://github.com/cdaniel/atlas2/wiki/img/scenariorelated.png]]

The `Diff` button has a bit more spectacular results - it compares the map with its ancestor.
[[https://github.com/cdaniel/atlas2/wiki/img/scenariodiff.png]]
* newly added nodes are green
* modified nodes are yellow, and, if their evolution was changed, their old perception is shown
* deleted nodes are marked red.

**Note that after component is deleted and readded with the same name,**
**it is considered to be a _new_ one, not a _modified_ one.**

**Note that the scenario list tab shows only scenarios starting with the current one**
It means that once you mark certain scenario as current, past scenarios belong to the past.
The data is stored, but difficult to access. This will be changed in the future.
