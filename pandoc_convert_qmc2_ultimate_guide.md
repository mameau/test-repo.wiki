\_\_TOC\_\_ A comprehensive guide to using QMC2 - all information in
this guide is based on QMC2 v0.52+ (relevant code changes since v0.52
are listed in [this
section](#Code_changes_relevant_for_this_document "wikilink"))

## Introduction

QMC2 is a graphical `<i>`{=html}front-end`</i>`{=html} based on
[Qt](http://www.qt.io/) for the great [M.A.M.E.](http://mamedev.org/)
emulator. As a front-end it needs access to the emulator binary
(executable file) and some of its data in order to be useful in any way.

Binary QMC2 packages are meanwhile created for many platforms and
distributions (see [binary
packages](http://qmc2.batcom-it.net/index.php/download/#binaries) in the
official QMC2 download section). They should either include everything
else that\'s required or take care of any package dependencies, which
usually does not mean that MAME is automatically included as well.

Building QMC2 from source requires a bit more than that and is described
in [this section](#Building_and_installing_QMC2_from_source "wikilink").

## Required MAME version {#required_mame_version}

Since QMC2 0.195 the required minimum version of MAME is **0.195**! If
you\'re not using this version (at least), please upgrade MAME before
going on.

## Starting QMC2 for the first time {#starting_qmc2_for_the_first_time}

When QMC2 is started for the first time, you\'ll be presented with the
setup wizard that will guide you through the initial setup of QMC2:

  --------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------
  ![Setup wizard: welcome screen](Setup-wizard-1.png "Setup wizard: welcome screen"){width="200"}                       ![Setup wizard: choose emulator executable file](Setup-wizard-2.png "Setup wizard: choose emulator executable file"){width="200"}   ![Setup wizard: probing executable](Setup-wizard-3.png "Setup wizard: probing executable"){width="200"}
  ![Setup wizard: mame.ini / ui.ini import](Setup-wizard-4.png "Setup wizard: mame.ini / ui.ini import"){width="200"}   ![Setup wizard: adjust emulator settings](Setup-wizard-5.png "Setup wizard: adjust emulator settings"){width="200"}                 ![Setup wizard: finish setup](Setup-wizard-6.png "Setup wizard: finish setup"){width="200"}
  --------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------

Later on the classic welcome screen will be displayed when you pass the
`-r` (*reconfigure*) argument on the [QMC2 command
line](#Command_line_arguments_2 "wikilink"), or by selecting the
*Relaunch setup wizard* item from the *Tools* menu in QMC2\'s main
menu-bar. From there you can also relaunch the setup wizard again if you
like. Both ways allow you to easily change the most important emulator
related settings - i.e. to select a different emulator binary or switch
to another GUI style / language - before actually starting up. All other
settings will remain unchanged.

  ---------------------------------------------------------------------------------------------------------
  ![QMC2-(SDL)MAME welcome screen](Qmc2-sdlmame-welcome.png "QMC2-(SDL)MAME welcome screen"){width="300"}
  ---------------------------------------------------------------------------------------------------------

When either the setup wizard is *finished* or the welcome dialog\'s *OK*
button is pressed, QMC2\'s main widget will be opened and all required
data will be read from the emulator (or from
[caches](#Cache_files_.2F_folders "wikilink"), if available).

### Single-instance check {#single_instance_check}

To avoid confusion of the stored setup, it\'s important that only one
`<i>`{=html}instance`</i>`{=html} of QMC2 is running at a time (under
the same user\'s account), so it checks this before it actually starts:

  --------------------------------------------------------------------------------------------------------------------------
  ![Single-instance check warning message](Qmc2-sdlmame-single-instance-check.png "Single-instance check warning message")
  --------------------------------------------------------------------------------------------------------------------------

When you see this message, it simply means that QMC2
`<i>`{=html}thinks`</i>`{=html} another instance of its kind is already
running because the corresponding flag in the stored setup hasn\'t been
cleared (yet). However, this could just be the result of a previous
crash or an external kill, so don\'t be surprised when this message box
pops up instead of the GUI. Just decide what should be done: exit now,
accept once or ignore completely. When you\'re sure that there\'s no
other instance running, select `<i>`{=html}once`</i>`{=html}!

If you decide to ignore this and multiple instances of QMC2
`<b>`{=html}are`</b>`{=html} currently running under your account,
configuration changes may only be valid for the `<i>`{=html}last
standing`</i>`{=html} instance! However, this has no impact on the
consistency of the data, which means that it\'s basically not very
harmful. So there\'s an option in the [front-end
configuration](#GUI "wikilink") to switch this check on/off at any time.
But since some of your recent changes to whatever settings may get lost,
we do `<b>`{=html}not`</b>`{=html} recommend to ignore this completely!

Note that by using different [configuration
paths](#Configuration_path "wikilink") you still CAN use multiple
instances of QMC2 safely!

Also, single-instance checking is not performed for [`<i>`{=html}QMC2
Arcade`</i>`{=html}](#Arcade_mode "wikilink") which was designed to
cleanly run multiple times.

### ROM path verification {#rom_path_verification}

Because the ROM path is so essential for making the emulator even work,
QMC2 will pop up a warning message if there are any obvious problems
with its current setting (i.e. a directory doesn\'t exist or isn\'t
accessible):

  --------------------------------------------------------------
  ![ROM path warning](Rom-path-warning.png "ROM path warning")
  --------------------------------------------------------------

Additionally you\'ll find corresponding warnings in the [front-end
log](#Front-end_log "wikilink"):

`12:54:12.110: WARNING: ROM path '/home/games/mame/roms2' doesn't exist`\
`12:54:12.114: WARNING: ROM path '/home/games/mame/roms3' doesn't exist`

Unless you choose to `<i>`{=html}ignore`</i>`{=html} this message it
will continue to check the ROM path setting and pop up this warning in
case of trouble. The check is done each time after QMC2 has initially
loaded the machine list.

## The GUI\'s main widget {#the_guis_main_widget}

### Components

The main widget consists of three major components (or areas): the
machine list `<b>`{=html}(1)`</b>`{=html}, the machine specific details
`<b>`{=html}(2)`</b>`{=html} and a collection of widgets with special
functions `<b>`{=html}(3)`</b>`{=html}:

  -------------------------------------------------------------------------------------------------------------------------
  ![QMC2\'s main widget components](Qmc2-sdlmame-main-widget-components.png "QMC2's main widget components"){width="800"}
  -------------------------------------------------------------------------------------------------------------------------

The [software detail widget](#Software_detail-widget "wikilink") is
counted as component **(4)**, BTW, and usually takes the place of
component **(3)** unless it\'s *undocked*.

### General layout {#general_layout}

The areas are separated with so called *splitters* \-- a horizontal
splitter between `<b>`{=html}(1)`</b>`{=html} and
`<b>`{=html}(2)`</b>`{=html}/`<b>`{=html}(3)`</b>`{=html}, and a
vertical splitter between `<b>`{=html}(2)`</b>`{=html} and
`<b>`{=html}(3)`</b>`{=html}. You can use these splitters to setup the
space each area should take. Any value between 0% and 100% of the space
is allowed, so you can even effectively hide a component completely if
you will.

The component arrangement as well as the order and visibility of the
individual features contained in each component can be configured
through the component setup dialog:

  --------------------------------------------------------------------------------
  ![Component setup dialog](Component-setup-dialog.png "Component setup dialog")
  --------------------------------------------------------------------------------

Should a component be **completely** disabled (by disabling all its
features) the corresponding splitter will be hidden to make room for the
remaining components which will automatically maximize to actually use
the additional space. When one or more features of the respective
component are reenabled, the corresponding splitter is shown again and
you\'d have to drag it from the corner to its desired place.

The area and orientation in which the tab-widget\'s header of each
component is displayed can be customized through context-menus that are
accessible when you right-click a tab-widget\'s header:

  ------------------------------------------------------------------------------------------------------------------------
  ![Tab-widget header position and orientation](Tab-header-orientation.png "Tab-widget header position and orientation")
  ------------------------------------------------------------------------------------------------------------------------

The *North*, *South*, *West* and *East* items define the desired
tab-header position, the *Component setup* menu-item would take you
directly to the corresponding page of the component setup.

**IMPORTANT:** Due to a Qt limitation, certain features which are
realized as *corner widgets* (of these tab-widgets) will only work
correctly when the tab-header position is set to *North* or *South*!

### Views

The machine list `<b>`{=html}(1)`</b>`{=html} can be viewed in two or -
when also using [catver.ini](http://www.progettoemma.net/?catlist)
and/or
[category.ini](http://sourceforge.net/p/qmc2/code/HEAD/tree/trunk/data/cat/category.ini?format=raw) -
in three/four different ways: a full-detail view (also called the
`<i>`{=html}master list`</i>`{=html}) which you are presented with in
the first place, a hierarchical parent/clone view, a category- and a
version-oriented view.

There\'s a drop-down menu in the bottom area of component
`<b>`{=html}(1)`</b>`{=html} to select the view, or you can use the
respective menu items and/or their
[keyboard-shortcuts](#Shortcut_keys "wikilink") to switch between views:

  ---------------------------------------------------------------------------------------------------------------------
  ![View-selection menu and keyboard-shortcuts](Menu-view-selection.png "View-selection menu and keyboard-shortcuts")
  ---------------------------------------------------------------------------------------------------------------------

#### Machine list with full detail {#machine_list_with_full_detail}

This is the main view or `<i>`{=html}master list`</i>`{=html} which
contains all XML details read and displayed on demand when you click on
the \'+\' symbols to expand the tree.

It\'s the only list which can optionally also be filtered by the status
of your ROMs. Filtering just means to hide or show items in the list
that match your current filter. There\'s a second drop-down menu only
visible in this view (right of the view-selector) to toggle ROM states
on and off:

  --------------------------------------------------------------------------------------------------------------------------------------------------
  ![Machine list statistics and the ROM state filter menu](Rom-stats-and-state-filter.png "Machine list statistics and the ROM state filter menu")
  --------------------------------------------------------------------------------------------------------------------------------------------------

Also note the machine list statistics in the lower left corner. Please
refer to [this section](#Meaning_of_ROM-_and_software-states "wikilink")
for an explanation of the letters / colors / counters and their
individual meanings.

The progress-bar right of it is used to indicate any active processing
on machine items.

On POSIX-compliant systems, there\'s also an optional
`<i>`{=html}physical memory usage`</i>`{=html} indicator (displayed
vertically and right of the progress-bar when enabled \-- it\'s shown in
the screen-shot above, just below the ROM state filter button / menu).

#### Hierarchical parent/clone view {#hierarchical_parentclone_view}

The hierarchical parent/clone view visualizes in a tree which sets are
clones of other (parent) sets, thus making a smaller (top-level) list in
case you\'re mostly interested in the (still many)
`<b>`{=html}different`</b>`{=html} machines there are and which
`<i>`{=html}implicit dependencies`</i>`{=html} exist between sets:

  -------------------------------------------------------------------------------------------
  ![Hierarchical parent/clone view](Parent-clone-view.png "Hierarchical parent/clone view")
  -------------------------------------------------------------------------------------------

#### Category view {#category_view}

This view is available when
[catver.ini](http://www.progettoemma.net/?catlist) and/or
[category.ini](http://sourceforge.net/p/qmc2/code/HEAD/tree/trunk/data/cat/category.ini?format=raw)
have been downloaded and their use has been activated in the [front-end
configuration](#Files_and_directories "wikilink"). It shows the machines
below the categories they were classified for:

  -----------------------------------------------------
  ![Category view](Category-view.png "Category view")
  -----------------------------------------------------

#### Version view {#version_view}

This view is also available when the use of
[catver.ini](http://www.progettoemma.net/?catlist) has been activated.
It summarizes machines that were added in a specific version of the
emulator:

  --------------------------------------------------
  ![Version view](Version-view.png "Version view")
  --------------------------------------------------

#### Customizing columns {#customizing_columns}

Besides the current sort-order and -criteria (which are
`<i>`{=html}global`</i>`{=html} settings), the positions, widths and
visibility-states of each view\'s columns can be customized
individually. To switch columns on and off, right-click on a view\'s
header and select the column you want to toggle in the context-menu
that\'s popping up:

  --------------------------------------------------------------------------------------
  ![Customizing column visibility](Column-toggles.png "Customizing column visibility")
  --------------------------------------------------------------------------------------

There\'s also `<i>`{=html}Reset`</i>`{=html} item at the end of the
column-visibility menu. When activated, this will make all contained
columns visible and stretch them equally (it will not reset the column
order, though).

### Searching for machines {#searching_for_machines}

The machine search is a case-insensitive wild-card search that adds
implicit globs (`*`) around each word which can be negated by using `^`
for the start of a word or `$` for the end of a word.

For example, typing `s f z a j` results in `<i>`{=html}Street Fighter
Zero 2 Alpha (Japan 960805)`</i>`{=html}. Entering `games$` would
display all titles ending in the word `<i>`{=html}games`</i>`{=html}
(like `<i>`{=html} \'88 Games`</i>`{=html} and a few more). When you\'d
add a space character after the `$`, the result would contain titles
where the sub-string `<i>`{=html}games`</i>`{=html} is at the end of a
word, `<b>`{=html}not`</b>`{=html} ending in it (like `<i>`{=html}Galaxy
Games StarPak 2`</i>`{=html} and others). Same holds for the use of the
special `^` character, just specifying the
`<i>`{=html}beginning`</i>`{=html} of a title (or a word -
`<b>`{=html}not`</b>`{=html} at the beginning of the title - when a
space character is added `<i>`{=html}before`</i>`{=html} it).

As you can see, this allows you to navigate to specific machines with a
minimum number of keystrokes \-- or if you only remember parts of its
name, QMC2 can help you to quickly find what you\'re searching for:

  ----------------------------------------------------------------------------
  ![Searching for machines](Searching-machines.png "Searching for machines")
  ----------------------------------------------------------------------------

You can also add the well known wild-card characters `*` (=
`<i>`{=html}any number of characters of any type`</i>`{=html}) and `?`
(= `<i>`{=html}exactly one character of any type`</i>`{=html})
explicitly if you like. For instance, searching for `s f zero?3`
produces a slightly more concrete result than just `s f zero 3`.

The search pattern is matched against the machine descriptions (or
`<i>`{=html}long names`</i>`{=html} / `<i>`{=html}titles`</i>`{=html})
as well as their IDs (or `<i>`{=html}short names`</i>`{=html} /
`<i>`{=html}set names`</i>`{=html}). So in case of (former) MESS sets,
for example, entering search strings like `super nintendo` or `snes`
would return intersecting results.

**Note that special characters such as \$, (, ), \*, +, ., ?, \[, \],
\^, {, \|, } and \\ must be *escaped* when they are meant literally!**

Escaping is done by putting an extra \\ (backslash) character before the
special character in question. For example, the search pattern `bra\$`
would find \'Bra\$il (Version 3)\' (find a literal \"\$\" after the
sub-string \"bra\") as apposed to `bra$` which would find any system
name or ID that *ends* on \"bra\".

### Favorites and play-history {#favorites_and_play_history}

You can add machines you like most to the
`<i>`{=html}favorites`</i>`{=html} list so you no longer need to search
for them. They are sorted in ascending alpha-numerical order.

QMC2 also automatically keeps track of the machines you
`<i>`{=html}played`</i>`{=html} (launched). This list will grow over
time as you launch more and more sets, and the order in which they are
listed corresponds to the time they were played (newest first).

Both lists are saved and restored when the machine list is (re-)loaded
(or QMC2 starts/quits) and can be managed through their context-menus.

Note that a more or less complete rewrite is planned for both lists that
will morph them into full-featured `<i>`{=html}individual
views`</i>`{=html}, and in case of the favorites-list will also allow
you to group entries in `<i>`{=html}personal categories`</i>`{=html}.

### Machine specific details {#machine_specific_details}

Each machine has its own set of related information like images (in-game
screen shots, cabinet images, PCB photos etc.), machine specific
descriptions, community (web) resources, developer WIP information,
`<i>`{=html}local`</i>`{=html} emulator and/or device setups, built-in
access to related YouTube videos and more.

All these `<i>`{=html}details`</i>`{=html} are displayed in area
`<b>`{=html}(2)`</b>`{=html} of the [main
widget](#Components "wikilink"), and you can freely control which
details are to be activated (or disabled) and in which order they are
shown in the tab-widget through the *component setup* dialog (see
*Tools* -\> *Options\...* -\> *Front end* -\> *GUI* -\> *Component
setup\...*):

  ---------------------------------------------------------------------------------------------
  ![Component setup (machine detail)](Component-setup.png "Component setup (machine detail)")
  ---------------------------------------------------------------------------------------------

The only detail **you can\'t disable** is **the emulator configuration
tab**!

BTW, the order can also be customized directly in the GUI by dragging
the tabs around.

#### Images

QMC2 can handle images of in-game / run-time screen shots (previews),
flyers, cabinets, control panels, marquees, title screens and PCBs
stored in directories, ZIP- or 7z-archives. Besides that you can define
and use as many *additional artwork classes* as you like.

All images are loaded on demand and kept in an in-memory [LRU
cache](http://en.wikipedia.org/wiki/Cache_algorithms#Least_Recently_Used).
Its maximum size is 64 MB as per default (this is usually more than
enough, but can be changed in the [`<i>`{=html}GUI`</i>`{=html} section
of the front-end configuration](#GUI "wikilink") \-- the absolute
minimum size is 1 MB). This includes software snap-shots, which are no
machine details but used in the [software-list
detail](#Software_lists "wikilink").

Available image formats can be activated/deactivated and prioritized
using the `<i>`{=html}format setup dialog`</i>`{=html} that you can
reach through the [`<i>`{=html}Files / Directories`</i>`{=html} section
of the front-end configuration](#Files_and_directories "wikilink"). The
default image format which QMC2 uses when nothing else has been
specified for a certain artwork class is `<i>`{=html}Portable Network
Graphics`</i>`{=html} (PNG).

Note that although machine `<i>`{=html}icons`</i>`{=html} are images as
well, they are handled differently in the main GUI and are
`<b>`{=html}loaded at once`</b>`{=html} during start-up. Also, they are
not kept in the global image cache but in an individual cache (actually
a `<i>`{=html}dictionary`</i>`{=html}). The more icons you present to
QMC2 (and the larger they are), the more memory will be required for the
in-memory `<i>`{=html}icon cache`</i>`{=html}. QMC2 Arcade, however,
handles icons exactly in the same way as all other images.

You will have to tell QMC2 where to search for images of which type,
which can be done in the [front-end
configuration](#Files_and_directories "wikilink").

Please also read [this
FAQ](QMC2_FAQ#What_do_I_have_to_do_to_make_QMC2_access_my_image_.26_icon_collections.3F "wikilink")
for more information on how the images have to be stored and what\'s
recommended for best performance!

#### Emulator configuration {#emulator_configuration}

QMC2 configures each emulator it launches from the [global
setup](#Global_configuration "wikilink") and
`<i>`{=html}optionally`</i>`{=html} overwrites individual parameters
with local (or machine-specific) settings, which you can edit on this
tab:

  ------------------------------------------------------------------------------------------------------------------------
  ![Machine specific emulator configuration](Local-emulator-configuration.png "Machine specific emulator configuration")
  ------------------------------------------------------------------------------------------------------------------------

There are `<b>`{=html}many`</b>`{=html} options, so it may seem hard to
quickly find what you\'re after. But there\'s a (hidden) feature which
supports you in this: click into the tree-widget with all the emulator
configuration options (so it gets the input focus) and start typing the
name of the option you\'re searching for. A small editor-widget will pop
up with the text you enter and all matches in the configuration-tree
will be high-lighted / expanded as you type. The editor will close
itself when escape is pressed or after an idle time of 2 seconds. This
works for both the global and the machine-specific settings, BTW.

In case you\'ve previously registered any [`<i>`{=html}foreign
emulators`</i>`{=html}](#Additional_.28foreign.29_emulators "wikilink"),
the drop-down list on the top of this page would allow you to select a
different emulator than the `<i>`{=html}default`</i>`{=html} one.
Foreign emulators are not explicitly configured by QMC2, but will be
passed the arguments as specified in the registration \-- so that\'s
completely up to you! To indicate this, the configuration widget \-- as
well as the [device-mapper](#Device_configurations "wikilink") and
[software-list](#Software_lists "wikilink") features \-- will be
disabled (grayed out) when a non-default emulator is selected.

The tool-buttons in the right-most `<i>`{=html}Action`</i>`{=html}
column allow you to quickly reset an individual option\'s value to its
global default, to revert the setting to the currently stored value (if
any, otherwise the global default value will be used) or to store the
respective setting to `<i>`{=html}qmc2.ini`</i>`{=html} (storing can
actually mean to remove the setting if it\'s the same as the global
value). The action tool-buttons will be enabled / disabled dynamically,
according to their setting\'s current
`<i>`{=html}ini-state`</i>`{=html}. So if a value has been changed, or
its value is different than the global default, this will give you a
quick indication.

The bottom part of this page allows you to import/export ini-files
from/to MAME. In contrast to the [global
setup](#Global_configuration "wikilink"), where these functions affect
`<i>`{=html}mame.ini`</i>`{=html}, the ini-files meant here are
`<i>`{=html}\<machinename\>.ini`</i>`{=html}.

It\'s recommended to also read [this
FAQ](QMC2_FAQ#I.27m_having_trouble_to_set_up_the_emulator_configuration._Am_I_missing_something.3F "wikilink")
for a better understanding of QMC2\'s way of configuring emulators.

#### Machine information {#machine_information}

Some enthusiasts in the MAME communities collected additional textual
information about many of the emulated machines, which QMC2 supports in
the form of its so called `<i>`{=html}machine info DB`</i>`{=html} \--
a.k.a.
[history.dat](http://www.arcade-history.com/index.php?page=download) and
[sysinfo.dat](http://git.redump.net/cgit.cgi/mess/plain/sysinfo.dat).

When enabled in the [front-end
configuration](#Files_and_directories "wikilink") and data is available
for a specific machine, the information will be interpreted and
presented in the following way:

  -------------------------------------------------------------------------------------
  ![Machine information database](Machine-info-db.png "Machine information database")
  -------------------------------------------------------------------------------------

The data is stored in memory when the machine list is (re-)loaded and
can optionally be (de-)compressed on-the-fly, which usually saves about
90% of the otherwise required space. In-memory compression makes the
initial loading of this data `<i>`{=html}a bit`</i>`{=html} slower, but
you won\'t recognize it anywhere else.

#### Emulator information {#emulator_information}

Similar to the [machine information](#Machine_information "wikilink"),
there\'s another information resource called the `<i>`{=html}emulator
info DB`</i>`{=html} \-- a.k.a.
[mameinfo.dat](http://www.mameworld.info/mameinfo/) and
[messinfo.dat](http://www.progettosnaps.net/messinfo). It contains
driver-related WIP information from the MAME developers.

When enabled in the [front-end
configuration](#Files_and_directories "wikilink") and data is available
for a specific machine, the information will be shown like this:

  -----------------------------------------------------------------------------------
  ![Emulator information database](Emu-info-db.png "Emulator information database")
  -----------------------------------------------------------------------------------

The available data is loaded together with the machine list and can
optionally be compressed in memory (see [machine
information](#Machine_information "wikilink") for details).

#### Software lists {#software_lists}

Software-lists themselves are part of MAME (see the
`<i>`{=html}hash`</i>`{=html} directory) and QMC2 has to know where this
`<i>`{=html}hashpath`</i>`{=html} is in order to scan the available
`<i>`{=html}known software`</i>`{=html} and to cache that information
for later use.

`<b>`{=html}Make sure the `<i>`{=html}hashpath`</i>`{=html} setting has
been set up correctly in the [global emulator
configuration](#Global_configuration "wikilink") before going
on!`</b>`{=html}

In case you specified a wrong value for *hashpath* before (or none at
all) you\'d have to force QMC2 to recreate the software-list cache! To
do so, select *Tools* -\> *Clean up\...* -\> *Clear software-list cache*
from the menu.

Please note that the use of software-lists requires the software to be
stored in the `<i>`{=html}expected`</i>`{=html} way, and QMC2 has no
control over this (other than knowing the local ROM paths through the
`<i>`{=html}rompath`</i>`{=html} setting). All rules apply in the same
way as if QMC2 were not used (in short, with software-lists you pretty
much HAVE TO use `<rompath>/<software-list-name>/<software-name>.zip`
\-- for details, see the [MESS User\'s
Manual](http://mess.redump.net/mess/howto#software_lists)).

  ------------------------------------------------------------------
  ![Software list](Software-list.png "Software list"){width="800"}
  ------------------------------------------------------------------

When the software-list data is not cached (or not
`<i>`{=html}current`</i>`{=html}), initial loading will require a bit of
time and you\'ll have to wait until the data has been fully scanned.
Cached data will load much faster.

The list of `<i>`{=html}known software`</i>`{=html} for the currently
selected system contains all software entries that are available for it,
sometimes even from multiple lists.

Software entries you like most can be added to the
`<i>`{=html}favorites`</i>`{=html} list. This includes the ability to
combine the saved entry with a previously created [device
configuration](#Device_configurations "wikilink") (selected from the
drop-down menu on the top of this page).

You can search within the known software on the
`<i>`{=html}search`</i>`{=html} page of this widget, which uses a
similar algorithm and pattern-syntax as the [machine
search](#Searching_for_machines "wikilink").

All pages allow for directly launching the emulator with a selected
software, either from the context-menu of each entry or via the tool
buttons on the top.

The columns of each of the three lists can be customized in the same way
as the columns of the [machine list
views](#Customizing_columns "wikilink").

Use the `<i>`{=html}reload`</i>`{=html} button (top-left) to reload all
data related to the current system\'s software-list(s) from cache.

Right of it you\'ll find a toggle-button (filter icon) for
software-compatibility filtering: when enabled, only software-titles
that are supposed to be `<i>`{=html}compatible`</i>`{=html} with the
respective model of this system will be shown (for instance NTSC/US vs.
PAL/EU models). Of course, this only works when that sort of information
is included in the software-list\'s data (which is true for just a few
lists) and ignored otherwise.

The second toggle-button (magnifier icon) will enable/disable the
[`<i>`{=html}software-detail
widget`</i>`{=html}](#Software_detail-widget "wikilink"), a special
widget which will be shown as a (temporary) replacement for component
`<b>`{=html}(3)`</b>`{=html}.

The third toggle-button (ROM icon) will enable/disable
`<i>`{=html}software-state checking & caching`</i>`{=html}. Just as with
system ROMs, software sets have similar states which will be indicated
as colored icons on the `<i>`{=html}Title`</i>`{=html} column. When
enabled, a drop-down menu will be attached to the button (hold button
down to open it) where you\'ll find the actual action to
`<i>`{=html}check software-states`</i>`{=html}.

Right of the software-state button you\'ll find two additional tool
buttons that have attached menus for
[analyzing](#Analyzing_sets_with_the_ROMAlyzer "wikilink") and
[rebuilding](#ROM_collection_rebuilder "wikilink") the current software
or complete software-lists. These *ROMAlyzer actions* are also available
through the context-menu of a software item, BTW. Depending on your
current [ROMAlyzer configuration](#ROMAlyzer_settings "wikilink"), the
*rebuild software* menu (button) may not be available, though.

The following two toggle-buttons (camera icon / flag icon) will
enable/disable the so called `<i>`{=html}automatic snap- or state-name
adjustment`</i>`{=html}. When one or both of these features are enabled,
QMC2 will launch the emulator with suitable values for the `-snapname`
and/or `-statename` parameters so that it creates
`<i>`{=html}clean`</i>`{=html} path-names for snapshot
(`<i>`{=html}F12`</i>`{=html}) and/or save-state files
(`<i>`{=html}Shift-F7`</i>`{=html}). As per default, snapshot images are
chosen in a way so that they can directly be used with the software-list
feature - without the hassle of renaming / reorganizing images
afterwards (but you may still have to move them to a different folder
perhaps, depends on your setup) - and save-state files will be cleanly
separated in sub-dirs below the state-directory. You can also customize
the exact naming patterns if you will \-- hold either button down for
its menu and select `<i>`{=html}Adjust pattern`</i>`{=html}!

The tool-buttons on the right are for exporting the current system\'s
software-list(s) to another format (ASCII or CSV), for favorites
management and to launch the system with the software-parts
`<i>`{=html}mounted`</i>`{=html} on suitable devices (see next section).

##### Mounting software-parts manually {#mounting_software_parts_manually}

Software-list entries can consist of one or multiple
`<i>`{=html}parts`</i>`{=html}, that is, the disk-, CD-, cartridge- or
whatever-images which made up said software at the time of its
publication.

QMC2 will usually decide on what part(s) are to be mounted on which
device(s) automatically, and this algorithm mainly depends on the
following things:

-   The available devices for the current machine
-   The available interfaces of these devices (for instance, a 5,25\"
    floppy-disk wouldn\'t fit into a 3,5\" drive)
-   The order in which the parts are listed in the software-list entry
    (for instance, when there\'s just one suitable floppy-drive, only
    \'flop1\' can be mounted, when there is a second drive, \'flop2\'
    will also be mounted, and so on)

This `<i>`{=html}auto-mount mode`</i>`{=html} will never mix parts from
different software-list entries, but use the currently selected
software\'s parts and nothing else.

That\'s nice for most software, but if you would like to have full
control over `<i>`{=html}what is mounted where`</i>`{=html}, you\'re
free to do so:

  ---------------------------------------------------------------------------------------------------------------------------------------
  ![Software list mount device selection](Software-list-mount-device-selection.png "Software list mount device selection"){width="800"}
  ---------------------------------------------------------------------------------------------------------------------------------------

The `<i>`{=html}megatech`</i>`{=html} driver is a nice example because
it directly shows what you can achieve with it.

Note that both modes (`<i>`{=html}manual`</i>`{=html} vs.
`<i>`{=html}automatic`</i>`{=html}) are mutually exclusive. That is,
devices are `<b>`{=html}either`</b>`{=html} mounted automatically
`<b>`{=html}or`</b>`{=html} manually.

Also note that there may be software-list entries containing parts that
are not compatible with any device interface, in which case QMC2 will
simply not allow you to mount them (as the emulator wouldn\'t mount them
as well, whatever you might try, at least not as parts from a
software-list entry). This could be a wanted situation when an entry is
just a placeholder for future use, so there\'s basically nothing wrong
with that, but it `<i>`{=html}could`</i>`{=html} also be a bug of the
software-list or -entry in question. If unsure, please contact the MAME
developers (and not us).

##### Software snaps {#software_snaps}

QMC2 also supports so called `<i>`{=html}software snaps`</i>`{=html},
that is run-time / in-game snapshots from any known software contained
in software-lists, displayed in their original size. This is shown in
the [screen shot above](#Software_lists "wikilink").

Software snapshots need to be placed in a separate directory (or
ZIP-/7z-archive), and its sub-directory structure has to reflect the
software-list names for which the respective images are valid.

For instance, software snapshots for the
`<i>`{=html}gamegear`</i>`{=html} software-list have to be stored in a
`<i>`{=html}gamegear`</i>`{=html} sub-directory, and image files in that
folder must be named exactly as their entry names in the software-list,
followed by a supported and activated format extension (for example
`<software-snap-folder>/gamegear/aladdin.png`). This applies to both the
directory- and the ZIP-/7z-based storage of software-snaps (in case of a
ZIP-/7z-archive `<software-snap-folder>` is omitted, of course).

As [mentioned above](#Images "wikilink"), software-snapshots will also
be stored in the global image cache.

Please refer to the [front-end
configuration](#Files_and_directories "wikilink") to setup the
software-snap folder as well as the [placement and
activation](#Machine-_.2F_Software-lists "wikilink") of the
snapshot-viewer.

#### Software detail-widget {#software_detail_widget}

There are so many known software titles nowadays that a specific widget
with detailed information about those seemed reasonable (and was thus
requested by our users).

QMC2 includes such a widget which, if enabled, will reuse the space of
[component `<b>`{=html}(3)`</b>`{=html}](#Components "wikilink")
whenever necessary. This so called *software detail widget* (a.k.a.
component **(4)**) is the first of a new class of widgets which can be
`<i>`{=html}docked`</i>`{=html} or `<i>`{=html}undocked`</i>`{=html} at
any time (through the tool-button in its top-right corner: ![Dock/undock
button](dock.png "Dock/undock button"){width="20"}). When undocked (or
floating), the space of component `<b>`{=html}(3)`</b>`{=html} will not
be used, but instead the widget will pop-up as an independent window
giving you full control over its size and position.

The software-specific details that are covered by this widget and
explained in the following sections are: a scaling snapshot-viewer, a
ProjectMESS look-up feature, an editor/viewer for personal notes about
each software and a (read-only) software-info browser. This list may be
expanded with additional details in the future, if applicable.

##### Software snapshots {#software_snapshots}

The same software-snapshots as [discussed
above](#Software_snaps "wikilink") are displayed in the
`<i>`{=html}Snapshot`</i>`{=html} tab of the software-detail widget, but
this time optionally (smoothly) scaled to fit the widget\'s
`<i>`{=html}view-port`</i>`{=html}. It shares the image cache-slots of
its unscaled pendant and is thus just an alternative view to the same
data:

  ---------------------------------------------------------------------------------------------------------------------------------------
  ![Software snapshot (software detail widget)](Software-detail-snapshot.png "Software snapshot (software detail widget)"){width="400"}
  ---------------------------------------------------------------------------------------------------------------------------------------

##### ProjectMESS look-up {#projectmess_look_up}

The [ProjectMESS](http://www.progettoemma.net/mess/) web-site is the
number one resource of aggregated information concerning software lists
on the internet, so inclusion of an automated look-up of said
information seemed reasonable and thus found its way into the
software-detail widget on the `<i>`{=html}ProjectMESS`</i>`{=html} tab:

  ----------------------------------------------------------------------------------------------------------------------------------------------
  ![ProjectMESS look-up (software detail widget)](Software-detail-projectmess.png "ProjectMESS look-up (software detail widget)"){width="400"}
  ----------------------------------------------------------------------------------------------------------------------------------------------

##### Software notes {#software_notes}

The `<i>`{=html}Software notes`</i>`{=html} tab allows for making
personal rich-text (HTML) notes about individual software-titles.

The notes-viewer is a [WYSIWYG](http://en.wikipedia.org/wiki/WYSIWYG)
editor in itself. Its WYSIWYG-editing capabilities are usually
sufficient for most cases, but they are still limited to what can be
done through the `<i>`{=html}execCommand()`</i>`{=html} JavaScript
function in [WebKit](http://www.webkit.org/), so there\'s also a
text-editor which lets you manually change the HTML code whenever there
are special requirements:

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  ![Personal software notes, WYSIWYG (software detail widget)](Software-detail-notes.png "Personal software notes, WYSIWYG (software detail widget)"){width="400"}   ![Personal software notes, HTML (software detail widget)](Software-detail-notes-html.png "Personal software notes, HTML (software detail widget)"){width="400"}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------

Please also see the `<i>`{=html}software-notes folder /
template`</i>`{=html} settings in the [front-end
configuration](#Files_and_directories "wikilink") section for more
information about the storage of software-notes and how to use a
[template](#Notes-templates "wikilink") to make note-editing easier.

BTW, technically inclined / interested users might want to pay attention
to the fact that the HTML editor is a
`<i>`{=html}`<b>`{=html}nested`</b>`{=html}`</i>`{=html} QMainWindow
with its own menu- and tool-bars, which is supposed to be
`<i>`{=html}impossible`</i>`{=html} in Qt :). It\'s based on the HTML
editor from the [Qt Labs graphics-dojo
project](http://qt.gitorious.org/qt-labs/graphics-dojo), heavily revised
with regard to its functionality and to be used within QMC2.

##### Software information {#software_information}

Besides MAME `<i>`{=html}history`</i>`{=html} information, recent
versions of [arcade-history.com\'s
history.dat](http://www.arcade-history.com/index.php?page=download) also
include a bug load of similar stuff for software-packages that are part
of software-lists. The software-detail contains a `<i>`{=html}software
info`</i>`{=html} tab that displays corresponding contents from the so
called `<i>`{=html}software info DB`</i>`{=html} when you enable /
configure it in the front-end\'s [files / directories
section](#Files_and_directories "wikilink") of the setup dialog.

  -----------------------------------------------------------------------------------------------------------------------------------------
  ![Software information (software detail widget)](Software-detail-info.png "Software information (software detail widget)"){width="400"}
  -----------------------------------------------------------------------------------------------------------------------------------------

#### Device configurations {#device_configurations}

***FIXME: This feature doesn\'t work at the moment because the way to
gather the required information has changed MAME-wise. A new
implementation is currently under development, however, it will not
function properly until MAME itself has been fixed (see also [this forum
topic](http://forums.bannister.org//ubbthreads.php?ubb=showflat&Number=111549)
about it).***

Many drivers can run without it (i.e. most calculators or chess
computers), but anytime you want to be able to read or write from/to
some device, you\'ll have to tell MAME what file it should use for which
device instance.

##### Device mappings {#device_mappings}

The `<i>`{=html}legacy`</i>`{=html} way to map files to devices in QMC2
is through the `<i>`{=html}device mappings`</i>`{=html} tab:

  -----------------------------------------------------------
  ![Device mappings](Device-mappings.png "Device mappings")
  -----------------------------------------------------------

To create a new `<i>`{=html}device configuration`</i>`{=html}, click on
the left-most tool button from the button-group in the top-right area of
the dialog.

Each configuration has to have a `<b>`{=html}unique`</b>`{=html} name,
so either enter a new name or simply choose a file for an instance and
let QMC2 select the configuration name for you (it\'s derived from the
name of the first selected file, and will automatically be named
`<i>`{=html}uniquely`</i>`{=html}).

To save the device configuration, press the right-most button, which
will now be enabled. The new setup will then be added to the list of
`<i>`{=html}stored device configurations`</i>`{=html} in the bottom
area. A configuration contained in this list can be
`<i>`{=html}played`</i>`{=html} as usual, or cloned, edited and removed
(see context-menu and corresponding tool buttons).

Note that when you\'re making changes to an
`<b>`{=html}existing`</b>`{=html} device configuration and
`<i>`{=html}play`</i>`{=html} that selection, the configuration changes
are saved automatically (or `<i>`{=html}implicitly`</i>`{=html})!

##### Slot options {#slot_options}

A number of systems also support `<i>`{=html}slots`</i>`{=html} where a
selection of emulated devices can be `<i>`{=html}plugged`</i>`{=html}.
This may also be saved as part of a `<i>`{=html}device
configuration`</i>`{=html} and can be set up on the second tab:

  --------------------------------------------------
  ![Slot options](Slot-options.png "Slot options")
  --------------------------------------------------

Note that the available slots and [device
instances](#Device_mappings "wikilink") are dynamically updated whenever
a device (here: a `<i>`{=html}slot option`</i>`{=html}) is plugged or
unplugged, and `<i>`{=html}nested`</i>`{=html} slots may appear or
disappear because of this as well.

For slot-devices that support BIOS selections, you\'ll also get a
drop-down list in the right-most column where you can choose the BIOS
from.

##### File chooser {#file_chooser}

The probably most popular method of configuring devices is the newer
`<i>`{=html}file chooser`</i>`{=html}, which will allow you to select
and automatically map any `<i>`{=html}free-standing`</i>`{=html} files
within your file-system with just a few clicks:

  --------------------------------------------------
  ![File chooser](File-chooser.png "File chooser")
  --------------------------------------------------

The file chooser will read directory contents in a separate thread and
will never block the GUI, even on folders with 10.000 or many more
files. The LCD counter in the bar on the top will indicate the progress
of current scanning activity, which can be interrupted at any time (i.e.
by choosing a different folder, changing the search-text, selecting a
different driver, \...).

Note that the file chooser can directly handle ZIP or 7z contents
(handled much like folders), so you can directly map files within
ZIP/7z-archives!

These 1:1 (`<i>`{=html}instance:file`</i>`{=html}) mappings can
optionally also be saved as `<i>`{=html}device
configurations`</i>`{=html}, which can be achieved by pressing the
left-most button on the top. Select the device instance from the
drop-down list next to it, and/or let QMC2 automatically choose one for
you from the `<i>`{=html}extension`</i>`{=html} of the currently
selected file\'s name (toggled by the check-able button right of the
instance-chooser).

In case you would like to `<i>`{=html}merge`</i>`{=html} the currently
set [device-mappings](#Device_mappings "wikilink") with the 1:1
file-chooser mapping, you have to activate this behavior through the
merge toggle-button (![](Merge-maps.png "Merge-maps.png"){width="16"}).
Of course, when there\'s an instance-overlap the mapping made with the
file-chooser will overwrite the one made on the `<i>`{=html}device
mappings`</i>`{=html} page.

Note that [slot-options](#Slot_options "wikilink") are implicitly
honored by the file-chooser. So whenever you\'ve set up any slot-options
that change the available devices (and their interfaces), the instance
drop-down list will be refreshed accordingly.

#### ProjectMESS system look-up {#projectmess_system_look_up}

This is (web) look-up for
[ProjectMESS\'s](http://www.progettoemma.net/mess/index.html) system
info pages:

  -------------------------------------------------------------------------------------------
  ![ProjectMESS system look-up](ProjectMESS-system-lookup.png "ProjectMESS system look-up")
  -------------------------------------------------------------------------------------------

#### YouTube videos and local movie files {#youtube_videos_and_local_movie_files}

***FIXME: YouTube data API v3 is currently not supported! As of v0.54
the \"Search videos\" tab is hidden because of this, the rest should
work fine though.***

Another online resource QMC2 supports directly is
[YouTube](http://youtube.com/). This feature includes support for local
movie files as well.

Quite a large number of videos related to arcade games, consoles, old
computer hard- and software and the emulation of those is available on
YouTube nowadays, so it seemed reasonable to create a built-in video
player for it (admittedly, the motivation was also driven by technical
interests of its author). It\'s really not just a
`<i>`{=html}gimmick`</i>`{=html}, but a very useful feature.

  --------------------------------------------------------------------------
  ![YouTube video widget](Youtube-video-widget.png "YouTube video widget")
  --------------------------------------------------------------------------

You can use the `<i>`{=html}search videos`</i>`{=html} page to find any
related videos as well as to play and/or `<i>`{=html}attach`</i>`{=html}
them to the current machine (attaching of videos is also possible by
`<i>`{=html}pasting`</i>`{=html} a YouTube video URL from the clipboard
on the `<i>`{=html}attached videos`</i>`{=html} page or on the
video-player itself, BTW).

`<i>`{=html}Attached videos`</i>`{=html} will include thumbnail images,
and these images will be cached on disk together with other relevant
video information (`<i>`{=html}YouTube cache`</i>`{=html}). This is done
mainly because YouTube doesn\'t like it when such information is
requested too often (which could lead to your IP address being blocked
by YouTube, so this has to be avoided!).

The `<i>`{=html}video player`</i>`{=html} itself (shown in the screen
shot above) allows you to select the preferred video-format and -quality
from `<i>`{=html}FLV 240P`</i>`{=html} up to `<i>`{=html}MP4
3072P`</i>`{=html}, corresponding to YouTube\'s video format IDs 5, 18,
22, 34, 35, 37 and 38 \-- see [this Wikipedia
article](http://en.wikipedia.org/wiki/YouTube#Quality_and_codecs) for
details. It\'s based on the [Phonon multimedia
framework](http://en.wikipedia.org/wiki/Phonon_(KDE)), does
`<b>`{=html}not`</b>`{=html} require `<i>`{=html}Flash`</i>`{=html} (but
`<b>`{=html}good`</b>`{=html} FLV and MP4 codecs!) and renders even HD
videos very nicely. If the preferred video format/quality is not
available, QMC2 automatically falls back to the `<i>`{=html}next
highest`</i>`{=html} format.

Please also check out the player\'s context-menu for further
functionality like full-screen playback, player-control and links to
corresponding YouTube sites. Note that when the player is in full-screen
mode, the only way to return to `<i>`{=html}windowed`</i>`{=html} mode
is by pressing the `<i>`{=html}full-screen toggle`</i>`{=html}
[shortcut-key](#Shortcut_keys "wikilink"), which is `F11` as per default
(the menu item\'s text will tell you what the key-sequence is, a
corresponding message will also be presented in a semi-transparent
overlay text-widget after the player has entered full-screen mode).

Also note that embedded playing may be disallowed for some videos. You
should get a corresponding warning message in the [front-end
log](#Front-end_log "wikilink") in these cases and the playback would
not start. Same basically holds for material which isn\'t allowed to be
played in your country, or any arbitrary errors.

A typical error message (i.e. for some music videos watched from
Germany) may look like this:

`09:55:27.593: video player: video info error: ID = 'xXxXxXxXxX', status = 'fail', errorCode = '150', errorText = '...'`

But music videos aren\'t what we want to watch anyway, right
![Smile :)!](Smiley.png "Smile :)!"){width="16"}!?

You\'ll basically have the same restrictions (if any) as with a
browser-embedded Flash-Player.

#### System notes {#system_notes}

Just as with [software
notes](The_'ultimate'_guide_to_QMC2#Software_notes "wikilink"), you can
store personal rich-text notes about each machine (or system) on the
system notes detail tab:

  --------------------------------------------------
  ![System notes](System-notes.png "System notes")
  --------------------------------------------------

Please also see the `<i>`{=html}system-notes folder /
template`</i>`{=html} settings in the [front-end
configuration](#Files_and_directories "wikilink") section for more
information about the storage of system-notes and how to use a
[template](#Notes-templates "wikilink") to make note-editing easier.

### Special widgets {#special_widgets}

Component `<b>`{=html}(3)`</b>`{=html} of the [main
widget](#Components "wikilink") consists of the front-end and emulator
logs, the emulator control panel, a built-in audio player and a simple
download manager.

#### Front-end log {#front_end_log}

The front-end logs many things, and informs you of any actions it
currently takes. It\'s the number one resource for trouble-shooting in
case something goes wrong.

Besides any warnings or fatal error messages it also contains
statistical information, many counters, provides feedback to the
emulators it currently manages, and includes performance-related
information such as timers for a number of initialization steps and
`<i>`{=html}jobs`</i>`{=html} (like a ROM audit).

  ----------------------------------------------------
  ![Front-end log](Frontend-log.png "Front-end log")
  ----------------------------------------------------

QMC2\'s front-end log is also written to file in the [QMC2 configuration
path](#Configuration_path "wikilink") (overwritten every time you
restart QMC2), named `<i>`{=html}qmc2-\<variant\>.log`</i>`{=html} (i.
e. `<i>`{=html}qmc2-sdlmame.log`</i>`{=html} or
`<i>`{=html}qmc2-mame.log`</i>`{=html}).

#### Emulator log {#emulator_log}

The emulator log contains all output running emulators may produce to
`<i>`{=html}stdout`</i>`{=html} or `<i>`{=html}stderr`</i>`{=html}.

QMC2 carries an internal sequence number for the emulators it launches
(#0, #1, #2, \...), and this number will be shown as part of every
message to distinguish between the output from multiple emulators:

  --------------------------------------------------
  ![Emulator log](Emulator-log.png "Emulator log")
  --------------------------------------------------

QMC2\'s emulator log is also written to file in the [QMC2 configuration
path](#Configuration_path "wikilink") (overwritten every time you
restart QMC2 and launch at least one emulation), named
`<i>`{=html}mame.log`</i>`{=html}.

#### Emulator control panel {#emulator_control_panel}

The `<i>`{=html}emulator control panel`</i>`{=html} lists every
currently running emulator launched by and under control of QMC2,
together with its internal ID, the name of the driver, the emulator\'s
process ID (PID), the current status of the emulation
(paused/running/stopped), any `<i>`{=html}output notifier`</i>`{=html}
names and values the emulation might produce (the first three LEDs are
handled individually, the rest of the notifiers will be displayed as
child-items in a tree) and the command used to spawn the process:

  --------------------------------------------------------------------------
  ![Emulator control panel](Emulator-control.png "Emulator control panel")
  --------------------------------------------------------------------------

Please refer to the list\'s context-menu for available actions related
to running emulators.

#### Audio player {#audio_player}

Well, OK, this one really `<b>`{=html}IS`</b>`{=html} a
`<i>`{=html}gimmick feature`</i>`{=html} \-- but having a built-in audio
player that `<i>`{=html}knows`</i>`{=html} when it has to shut up may
still be useful ![Smile :)!](Smiley.png "Smile :)!"){width="16"}!

  --------------------------------------------------
  ![Audio player](Audio-player.png "Audio player")
  --------------------------------------------------

The audio player utilizes the [Phonon multimedia
framework](http://en.wikipedia.org/wiki/Phonon_(KDE)) and should play
all audio formats the `<i>`{=html}backend API`</i>`{=html} supports. The
major player controls are also available as
[keyboard-shortcuts](#Shortcut_keys "wikilink") and should thus even be
controllable on cabinet-systems.

The front-end log will contain ID tag information whenever a new track
is started:

`18:35:40.995: audio player: track info: title = '2 Minutes To Midnight', artist = 'Iron Maiden', album = 'Powerslave', genre = 'Metal'`

You can also use it for many audio-streams (MP3, Ogg-Vorbis, etc.), and
when the stream contains that information, you\'ll be informed about new
`<i>`{=html}tracks`</i>`{=html} as well:

`18:39:58.416: audio player: track info: title = 'ROCK ANTENNE Heavy Metal', artist = '', album = 'ROCK ANTENNE Heavy Metal', genre = 'Rock'`\
`18:39:58.564: audio player: track info: title = 'MEGADETH - Set the world afire', artist = '', album = 'ROCK ANTENNE Heavy Metal', genre = 'Rock'`

#### Download manager {#download_manager}

Every download issued by the `<i>`{=html}MiniWebBrowser`</i>`{=html}
will be added to the `<i>`{=html}download manager`</i>`{=html}:

  --------------------------------------------------------------
  ![Download manager](Download-manager.png "Download manager")
  --------------------------------------------------------------

When you enable the `<i>`{=html}remove finished`</i>`{=html} check-box,
finished downloads are automatically removed from the download manager
after they\'ve been received completely (but not when there has been
some error).

Additionally, you\'ll find feedback about all downloads in the
[front-end log](#Front-end_log "wikilink"):

`14:16:04.484: download started: URL = http://qmc2.arcadehits.net/flyers/k.zip, local path = /home/rene/k.zip, reply ID = 280939072`\
`14:16:05.810: download finished: URL = http://qmc2.arcadehits.net/flyers/k.zip, local path = /home/rene/k.zip, reply ID = 280939072`

## Notes-templates {#notes_templates}

Creating [system-](#System_notes "wikilink") and
[software-notes](#Software_notes "wikilink") can be a very
time-consuming task, especially if you would like your notes to all look
quite similar (with regard to their formatting and the information they
provide), so QMC2 allows you to specify an HTML file that\'s used as a
`<i>`{=html}template`</i>`{=html} for automatic generation of notes.
When templates are used, data will only be saved on disk when it\'s
different than what the template creates, so you can use this in
conjunction with your personal notes. Don\'t be surprised, though, that
`<i>`{=html}saving`</i>`{=html} a note can actually result in the
`<i>`{=html}removal`</i>`{=html} of a file \-- if, and only if, there\'s
no customized data!

Notes-templates can use `<i>`{=html}macros`</i>`{=html} which will be
replaced with real data before rendering the HTML. See the tables below
for details.

`<b>`{=html}IMPORTANT`</b>`{=html}: When editing notes-templates, make
sure that the editor supports UTF-8 and stores the file with this
character encoding, otherwise certain characters may not be displayed
correctly!

### Using JavaScript {#using_javascript}

Notes templates can also include some `<i>`{=html}logic`</i>`{=html}
through JavaScript, so you can build templates that are extremely
flexible.

Note that all code contained in `<script> ... </script>` blocks will be
filtered whenever needed! If you want your JavaScript code to survive
the filtering, use `<script language="JavaScript"> ... </script>`.
However, any code that produces/changes the document\'s
`<i>`{=html}content`</i>`{=html} `<b>`{=html}must`</b>`{=html} be
filtered and cannot be used in this way!

You can also access the notes-editor object itself which is exposed to
JavaScript as `qmc2NotesEditorObject` (or `qmc2NEO`). This allows you to
call its
[`<i>`{=html}slots`</i>`{=html}](http://doc.qt.io/qt-4.8/signalsandslots.html)
(JS-invokable methods/functions) and/or access its data members directly
from your JavaScript template. Unless otherwise stated by the developers
(i.e. in this document) the `<b>`{=html}only`</b>`{=html} things you are
allowed to do is calling the slots described in the following sections.
Everything else can be considered `<i>`{=html}dangerous`</i>`{=html} and
is thus `<b>`{=html}unsupported`</b>`{=html}!

#### Image- and color-selection dialogs {#image__and_color_selection_dialogs}

-   `qmc2NEO.getColor([currentColor])`
    -   Opens a color-selection dialog and returns the selected color as
        an HTML color code string (`#rrggbb`).
    -   If `currentColor` is given, non-empty and valid, the dialog will
        use it as the initially selected color.
    -   Returns the value of `currentColor` (or an empty string when
        `currentColor` wasn\'t passed) when the
        `<i>`{=html}Cancel`</i>`{=html} button is pressed.
    -   Example:

`function selectColor() {`\
`        var color = localStorage['Example/SystemNotesTemplate/BackgroundColor'];`\
`        color = qmc2NEO.getColor(color);`\
`        localStorage['Example/SystemNotesTemplate/BackgroundColor'] = color;`\
`        if ( localStorage['Example/SystemNotesTemplate/BackgroundMode'] == 'color' )`\
`                qmc2NEO.loadCurrentTemplate();`\
`}`

-   `qmc2NEO.getImage([currentImage])`
    -   Opens a file-selection dialog and returns the chosen (image)
        file\'s absolute path.
    -   If `currentImage` is given, non-empty and the file/path exists,
        the dialog will use it as the initially selected file/path.
    -   Returns the value of `currentImage` (or an empty string when
        `currentImage` wasn\'t passed) when the
        `<i>`{=html}Cancel`</i>`{=html} button is pressed.
    -   Example:

`function selectImage() {`\
`        var image = localStorage['Example/SystemNotesTemplate/BackgroundImage'];`\
`        image = qmc2NEO.getImage(image);`\
`        localStorage['Example/SystemNotesTemplate/BackgroundImage'] = image;`\
`        var mode = localStorage['Example/SystemNotesTemplate/BackgroundMode'];`\
`        if ( mode == 'image-tiled' || mode == 'image-scaled' )`\
`                qmc2NEO.loadCurrentTemplate();`\
`}`

#### Accessing image data of built-in artwork classes {#accessing_image_data_of_built_in_artwork_classes}

-   `qmc2NEO.isZippedImage(imageType)`
    -   Determines if the image for a given `imageType` is loaded from a
        ZIP/7-zip archive or not.
    -   Use one of these for `imageType`: \'prv\' (preview), \'fly\'
        (flyer), \'cab\' (cabinet), \'ctl\' (controller), \'mrq\'
        (marquee/logo), \'ttl\' (title), \'pcb\' (PCB) or \'sws\'
        (software-snapshot).
    -   Returns `true` if the image is loaded from a ZIP/7-zip archive
        or `false` if images are loaded from regular folders/files.
    -   Example:

`if ( qmc2NEO.isZippedImage('cab') )`\
`        document.write(tr('Cabinet images are loaded from a ZIP or 7-zip archive!'));`\
`else`\
`        document.write(tr('Cabinet images are loaded from file URLs!'));`

-   `qmc2NEO.getImageData(imageType)`
    -   Returns the base64-encoded image data for a given `imageType`
        which you can use in `<img>` tags, or an empty string when
        something went wrong.
    -   Use one of these for `imageType`: \'prv\' (preview), \'fly\'
        (flyer), \'cab\' (cabinet), \'ctl\' (controller), \'mrq\'
        (marquee/logo), \'ttl\' (title), \'pcb\' (PCB) or \'sws\'
        (software-snapshot).
    -   When there\'s no image available for the currently selected
        machine, `qmc2NEO.getImageData()` returns the base64-encoded
        version of the `<i>`{=html}Ghostbusters`</i>`{=html} image
        instead.
    -   `<b>`{=html}Warning: The HTML can become
        `<i>`{=html}really`</i>`{=html} big for large images, and this
        will slow down image loading dramatically (also because it
        cannot be done asynchronously in this case)! So if you want
        notes-templates to perform nicely, you `<i>`{=html}have
        to`</i>`{=html} use folder-based image storage!`</b>`{=html}
    -   Example:

`function imageTag(imageType) {`\
`        var imgTag = "<img src=\"`[`data:image/png;base64`](data:image/png;base64)`," + qmc2NEO.getImageData(imageType) + "\"/>";`\
`        return imgTag;`\
`}`

-   `qmc2NEO.getIconData()`
    -   Returns the base64-encoded icon data for the currently selected
        machine which you can use in `<img>` tags.
    -   When there\'s no icon available, `qmc2NEO.getIconData()` returns
        an empty string.
    -   Example:

`function iconTag() {`\
`        var data = qmc2NEO.getIconData();`\
`        var imgTag = "<img src=\"";`\
`        if ( data == '' )`\
`                imgTag += "$GHOST_IMAGE$\"/>";`\
`        else`\
`                imgTag += "`[`data:image/png;base64`](data:image/png;base64)`," + data + "\"/>";`\
`        return imgTag;`\
`}`

#### Accessing image data of custom artwork classes {#accessing_image_data_of_custom_artwork_classes}

-   `qmc2NEO.customSystemArtwork()`
    -   Returns a string-list containing the names of all available
        custom artwork classes targeted for systems.
    -   Note that system artwork names may contain ampersands (`&`) for
        defining accelerator key-sequences, so you have to replace all
        occurrences of \'&\' with an empty string before displaying it
        as an artwork\'s name.

```{=html}
<!-- -->
```
-   `qmc2NEO.customSoftwareArtwork()`
    -   Returns a string-list containing the names of all available
        custom artwork classes targeted for software.
    -   Note that software artwork names may contain ampersands (`&`)
        for defining accelerator key-sequences, so you have to replace
        all occurrences of \'&\' with an empty string before displaying
        it as an artwork\'s name.

```{=html}
<!-- -->
```
-   `qmc2NEO.customArtworkZipped(artworkName)`
    -   Determines if the custom artwork class `artworkName` is loaded
        from a ZIP/7-zip archive or not.
    -   Returns `true` if images are loaded from a ZIP/7-zip archive or
        `false` if images are loaded from regular folders/files.

```{=html}
<!-- -->
```
-   `qmc2NEO.customSystemArtworkUrl(id, artworkName)`
    -   Returns the file URL of the custom system artwork `artworkName`
        for system `id`.
    -   Example:

`var customArtworkNames = qmc2NEO.customSystemArtwork();`\
`if ( customArtworkNames.length > 0 ) {`\
`    for (var i = 0; i < customArtworkNames.length; i++) {`\
`        var artworkName = customArtworkNames[i];`\
`        var readableArtworkName = artworkName.replace("&", "");`\
`        document.write("<p><b>" + readableArtworkName + "</b></p>");`\
`        if ( qmc2NEO.customArtworkZipped(artworkName) )`\
`            document.write("<img width=\"50%\" src=\"`[`data:image/png;base64`](data:image/png;base64)`," + qmc2NEO.customSystemArtworkData('$ID$', artworkName) + "\">");`\
`        else`\
`            document.write("<img width=\"50%\" src=\"" + qmc2NEO.customSystemArtworkUrl('$ID$', artworkName) + "\">");`\
`    }`\
`}`

-   `qmc2NEO.customSystemArtworkData(id, artworkName)`
    -   Returns the base64-encoded image data of the custom system
        artwork `artworkName` for system `id`.

```{=html}
<!-- -->
```
-   `qmc2NEO.customSoftwareArtworkUrl(listName, softwareName, artworkName)`
    -   Returns the file URL of the custom software artwork
        `artworkName` for software `softwareName` from software-list
        `listName`.
    -   Example:

`var customArtworkNames = qmc2NEO.customSoftwareArtwork();`\
`if ( customArtworkNames.length > 0 ) {`\
`    for (var i = 0; i < customArtworkNames.length; i++) {`\
`        var artworkName = customArtworkNames[i];`\
`        var readableArtworkName = artworkName.replace("&", "");`\
`        document.write("<p><b>" + readableArtworkName + "</b></p>");`\
`        if ( qmc2NEO.customArtworkZipped(artworkName) )`\
`            document.write("<img width=\"50%\" src=\"`[`data:image/png;base64`](data:image/png;base64)`," + qmc2NEO.customSoftwareArtworkData('$SOFTWARE_LIST$', '$SOFTWARE_NAME$', artworkName) + "\">");`\
`        else`\
`            document.write("<img width=\"50%\" src=\"" + qmc2NEO.customSoftwareArtworkUrl('$SOFTWARE_LIST$', '$SOFTWARE_NAME$', artworkName) + "\">");`\
`    }`\
`}`

-   `qmc2NEO.customSoftwareArtworkData(listName, softwareName, artworkName)`
    -   Returns the base64-encoded image data of the custom software
        artwork `artworkName` for software `softwareName` from
        software-list `listName`.

#### Querying XML data {#querying_xml_data}

-   `qmc2NEO.queryLocalXml(id, queryString, sort, systemEntityName)`
    -   Performs an [XQuery](http://doc.qt.io/qt-4.8/xmlprocessing.html)
        passed in `queryString` on the XML data from the system `id`.
    -   The `<i>`{=html}optional`</i>`{=html} boolean parameter `sort`
        specifies if the result list should be sorted or not (default:
        true).
    -   The `<i>`{=html}optional`</i>`{=html} string parameter
        `systemEntityName` was used to replace `<machine>` XML entities
        with a different name that you selected so you didn\'t need to
        change the query in case of different *emulator variants*.
        **This is *obsolete since v0.52* because there\'s only MAME now
        (i.e. the entity name is always `<machine>`).** If
        `systemEntityName` isn\'t an empty string, the given name **must
        not be used by any (sub-)entities or attributes**, so choose
        your poison wisely! Otherwise the data is not changed before the
        query is executed (default and backward-compatible behavior).
    -   Note: The query **must** evaluate to string(s)! Otherwise the
        result may be empty.
    -   Returns `true` when the query was valid and performed
        successfully, otherwise returns `false`.
    -   The XQuery variable `$xmlDocument` is predefined from C++ and
        bound to the actual XML data. You
        `<b>`{=html}should`</b>`{=html} specify it somewhere in your
        query to reference the XML in the form of `doc($xmlDocument)`
        (see example below). If the passed query misses this variable
        binding it\'s automatically prepended to the query string.
    -   Note that there\'s also a shorter *alias* function name for this
        (same parameter list):
        `qmc2NEO.queryXml(id, queryString, sort, systemEntityName)`
-   `qmc2NEO.getXmlResult()`
    -   Returns the result of the `<b>`{=html}last`</b>`{=html} XML
        query performed by `qmc2NEO.queryLocalXml()` as an array of
        strings (which may be empty if there were no matches or when the
        query failed).
    -   Example:

`document.write("<h3>" + tr('Software lists') + "</h3>");`\
`if ( qmc2NEO.queryLocalXml("$ID$", "doc($xmlDocument)//system/softwarelist/@name/string()", true, "system") ) {`\
`        var result = qmc2NEO.getXmlResult();`\
`        if ( result.length > 0 ) {`\
`                document.write("<p>" + tr('Associated software-lists:'));`\
`                for (var i = 0; i < result.length; i++)`\
`                        document.write((i > 0 ? ", " : " ") + result[i]);`\
`                document.write("</p>");`\
`        } else`\
`                document.write("<p>" + tr('This system has no associated software-lists.') + "</p>");`\
`} else`\
`        document.write(tr('XML query error!'));`

#### Video snaps {#video_snaps}

-   `qmc2NEO.videoSnapUrls(id)`
    -   Returns a list of file URLs of all videos valid for the system
        *id* and contained in any of your video snap folders.
    -   Example:

`...`\

```{=html}
<style type="text/css">
```
`    ...`\
`    video::-webkit-media-controls-fullscreen-button {`\
`        display:none !important;`\
`    }`\
`    video::-webkit-media-controls-current-time-display {`\
`        display:none !important;`\
`    }`\
`    ...`\

```{=html}
</style>
```
`...`\

```{=html}
<script>
```
`    var vsUrls = qmc2NEO.videoSnapUrls("$ID$");`\
`    if ( vsUrls.length > 0 ) {`\
`        document.write("<h4>" + tr("Video snaps") + "</h4>");`\
`        document.write("<video controls loop autoplay>");`\
`        for (var i = 0; i < vsUrls.length; i++)`\
`            document.write("<source src=\"" + vsUrls[i] + "\" />");`\
`        document.write("</video>");`\
`    }`\

```{=html}
</script>
```
`...`

#### DAT-info access functions {#dat_info_access_functions}

-   `qmc2NEO.systemInfo(id)`
    -   Returns the system-info string for the machine named
        `<i>`{=html}id`</i>`{=html}, or the translated text for \"no
        data available\" if there\'s no info entry.
    -   Example:

`document.write("<h4>" + tr("System info") + "</h4>" + qmc2NEO.systemInfo("$ID$"));`

-   `qmc2NEO.emuInfo(id)`
    -   Returns the emulator-info string for the machine named
        `<i>`{=html}id`</i>`{=html}, or the translated text for \"no
        data available\" if there\'s no info entry.
    -   Example:

`document.write("<h4>" + tr("Emulator info") + "</h4>" + qmc2NEO.emuInfo("$ID$"));`

-   `qmc2NEO.softwareInfo(list, id)`
    -   Returns the software-info string for the software named
        `<i>`{=html}id`</i>`{=html} from the software-list
        `<i>`{=html}list`</i>`{=html}, or the translated text for \"no
        data available\" if there\'s no info entry.
    -   Example:

`document.write("<h4>" + tr("Software info") + "</h4>" + qmc2NEO.softwareInfo("$SOFTWARE_LIST$", "$SOFTWARE_NAME$"));`

#### PDF manuals {#pdf_manuals}

-   `qmc2NEO.systemManualExists(id)`
    -   Returns the boolean value *true* if one or more paths to system
        manuals exist in the user-data database for the system named
        `<i>`{=html}id`</i>`{=html}, otherwise returns *false*.

```{=html}
<!-- -->
```
-   `qmc2NEO.systemManualPaths(id)`
    -   Returns a list of system manual paths (absolute paths) in the
        user-data database for the system named
        `<i>`{=html}id`</i>`{=html}. If no manuals were found, an empty
        list is returned.

```{=html}
<!-- -->
```
-   `qmc2NEO.systemManualUrls(id)`
    -   Returns a list of system manual file URLs formed from paths in
        the user-data database for the system named
        `<i>`{=html}id`</i>`{=html}. If no manuals were found, an empty
        list is returned.

```{=html}
<!-- -->
```
-   `qmc2NEO.openSystemManual(id)`
    -   Opens the system manual for the system named
        `<i>`{=html}id`</i>`{=html}. If more than one PDF manual exists,
        a selection-dialog will be shown. If no manuals were found, the
        operation will do effectively nothing.

```{=html}
<!-- -->
```
-   `qmc2NEO.softwareManualExists(list, id)`
    -   Returns the boolean value *true* if one or more paths to
        software manuals exist in the user-data database for the
        software named `<i>`{=html}id`</i>`{=html} in software-list
        `<i>`{=html}list`</i>`{=html}, otherwise returns *false*.

```{=html}
<!-- -->
```
-   `qmc2NEO.softwareManualPaths(list, id)`
    -   Returns a list of software manual paths (absolute paths) in the
        user-data database for the software named
        `<i>`{=html}id`</i>`{=html} in software-list
        `<i>`{=html}list`</i>`{=html}. If no manuals were found, an
        empty list is returned.

```{=html}
<!-- -->
```
-   `qmc2NEO.softwareManualUrls(list, id)`
    -   Returns a list of software manual file URLs formed from paths in
        the user-data database for the software named
        `<i>`{=html}id`</i>`{=html} in software-list
        `<i>`{=html}list`</i>`{=html}. If no manuals were found, an
        empty list is returned.

```{=html}
<!-- -->
```
-   `qmc2NEO.openSoftwareManual(list, id)`
    -   Opens the software manual for the software named
        `<i>`{=html}id`</i>`{=html} in software-list
        `<i>`{=html}list`</i>`{=html}. If more than one PDF manual
        exists, a selection-dialog will be shown. If no manuals were
        found, the operation will do effectively nothing.

#### Miscellaneous functions {#miscellaneous_functions}

-   `qmc2NEO.operatingSystemName()`
    -   Returns the name of the operating system we are on as a string.
    -   Possible values are `UNIX`, `Mac OS X`, `Windows` and
        `Other OS`.
    -   Example:

`if ( qmc2NEO.operatingSystemName() == 'Windows' )`\
`        document.write("`

```{=html}
<video width=\"100%\" autoplay loop>
```
\");

`else`\
`        document.write("`

```{=html}
<video width=\"100%\" loop controls poster=\"$VIDEO_THUMBNAIL$\">
```
\");

`document.write("`

\");

`document.write("`

```{=html}
</video>
```
\");

-   `qmc2NEO.loadCurrentTemplate()`
    -   Causes a reload of the current template (and returns
        `<i>`{=html}true`</i>`{=html} on successful completion or
        `<i>`{=html}false`</i>`{=html} in case of any error).
    -   This is useful whenever settings are changed that influence the
        template\'s look, and if you would like those settings to be
        applied on-the-fly.
    -   Note that there\'s an `<i>`{=html}alias`</i>`{=html} function
        for the same purpose: `qmc2NEO.reloadTemplate()`
    -   Example:

`function toggleHeaderFixed(enable) {`\
`        localStorage['Example/SystemNotesTemplate/HeaderFixed'] = enable ? 'true' : 'false';`\
`        qmc2NEO.loadCurrentTemplate();`\
`}`

-   `qmc2NEO.isBios(id)`
    -   Returns the boolean value `<i>`{=html}true`</i>`{=html} when the
        machine named `<i>`{=html}id`</i>`{=html} is a BIOS set,
        otherwise returns `<i>`{=html}false`</i>`{=html}.
    -   Example:

`if ( qmc2NEO.isBios("$ID$") )`\
`        document.write("$ID$ " + tr('is a BIOS set!'));`

-   `qmc2NEO.isDevice(id)`
    -   Returns the boolean value `<i>`{=html}true`</i>`{=html} when the
        machine named `<i>`{=html}id`</i>`{=html} is a device set,
        otherwise returns `<i>`{=html}false`</i>`{=html}.
    -   Example:

`if ( qmc2NEO.isDevice("$ID$") )`\
`        document.write("$ID$ " + tr('is a device set!'));`

-   `qmc2NEO.romStatus(id, translated)`
    -   Returns the ROM status string for the machine named
        `<i>`{=html}id`</i>`{=html}; when the optional boolean parameter
        `<i>`{=html}translated`</i>`{=html} is
        `<i>`{=html}true`</i>`{=html} (default
        `<i>`{=html}false`</i>`{=html}) the returned string will be
        translated.
    -   Example:

`document.write(tr('ROM status for') + " $ID$: " + qmc2NEO.romStatus("$ID$", true));`

-   `qmc2NEO.rank(id)`
    -   Returns the personal `<i>`{=html}rank`</i>`{=html} (an integer
        value from 0 to 5, inclusively) for the machine named
        `<i>`{=html}id`</i>`{=html}; the value 0 means that the system
        has no associated rank.
    -   Example:

`document.write(tr('Rank for') + " $ID$: " + qmc2NEO.rank("$ID$"));`

-   `qmc2NEO.comment(id)`
    -   `<b>`{=html}WIP-info: this function is `<i>`{=html}reserved for
        future use`</i>`{=html} and will always return an empty
        string!`</b>`{=html}
    -   Returns the personal `<i>`{=html}comment`</i>`{=html} for the
        machine named `<i>`{=html}id`</i>`{=html}, or an empty string
        (default) if the system has no associated comment.
    -   Example:

`document.write(tr('Comment for') + " $ID$: " + qmc2NEO.comment("$ID$"));`

-   `qmc2NEO.openLinkInDefaultBrowser(linkUrl)`
    -   Opens the given *linkUrl* in the system\'s default browser
        (whatever that is) \-- this can be useful when QMC2\'s built-in
        browser has issues with a URL or doesn\'t support a required
        protocol.
    -   Example:

`qmc2NEO.openLinkInDefaultBrowser("https://github.com/mamedev/mame/blob/master/src/mame/drivers/kickgoal.c");`

#### Using `<i>`{=html}HTML5 localStorage`</i>`{=html} for template-settings {#using_html5_localstorage_for_template_settings}

You also have the ability to store settings as key/value (string) pairs
via the `<i>`{=html}HTML5 localStorage`</i>`{=html} API:

`// writing a setting`\
`localStorage['key'] = 'value';`\
\
`// reading a setting`\
`document.write("<p>The stored value is " + localStorage['key'] + ".</p>");`

### System-notes template macros {#system_notes_template_macros}

Macros for data from the machine-list:

+----------------------+----------------------------------------------+
| Macro\               | Description\                                 |
| \-\-\--              | \-\-\--                                      |
+:=====================+:=============================================+
| \$DESCRIPTION\$      | System\'s title / description                |
+----------------------+----------------------------------------------+
| \$ID\$               | System\'s name / ID                          |
+----------------------+----------------------------------------------+
| \$PARENT_ID\$        | Parent\'s name / ID (empty if there is no    |
|                      | parent)                                      |
+----------------------+----------------------------------------------+
| \$MANUFACTURER\$     | The manufacturer of this system              |
+----------------------+----------------------------------------------+
| \$YEAR\$             | The year this system was first published     |
+----------------------+----------------------------------------------+
| \$CATEGORY\$         | The category of this machine                 |
+----------------------+----------------------------------------------+
| \$VERSION\$          | Emulator version this machine was added      |
+----------------------+----------------------------------------------+
| \$PLAYERS\$          | Number of players (or separate input         |
|                      | devices)                                     |
+----------------------+----------------------------------------------+
| \$ROM_TYPES\$        | Types of dumps included in the set (ROM/CHD) |
+----------------------+----------------------------------------------+
| \$DRIVER_STATUS\$    | The maturity status of the driver            |
|                      | (translated)                                 |
+----------------------+----------------------------------------------+
| \$DRIVER_STATUS_UT\$ | The maturity status of the driver            |
|                      | (untranslated)                               |
+----------------------+----------------------------------------------+
| \$ROM_STATUS\$       | The system-set\'s status (translated), see   |
|                      | [`<i>`{=html}ROM                             |
|                      | states`</i>`{=html}](#Mea                    |
|                      | ning_of_ROM-_and_software-states "wikilink") |
+----------------------+----------------------------------------------+
| \$ROM_STATUS_UT\$    | The system-set\'s status (untranslated), see |
|                      | [`<i>`{=html}ROM                             |
|                      | states`</i>`{=html}](#Mea                    |
|                      | ning_of_ROM-_and_software-states "wikilink") |
+----------------------+----------------------------------------------+
| \$SOURCE_FILE\$      | The driver\'s source file name               |
+----------------------+----------------------------------------------+
| \$IS_BIOS\$          | Set to \"true\" if the current machine is a  |
|                      | BIOS set, otherwise set to \"false\"         |
+----------------------+----------------------------------------------+
| \$IS_DEVICE\$        | Set to \"true\" if the current machine is a  |
|                      | device set, otherwise set to \"false\"       |
+----------------------+----------------------------------------------+

Image / video macros:

+----------------------+----------------------------------------------+
| Macro\               | Description\                                 |
| \-\-\--              | \-\-\--                                      |
+:=====================+:=============================================+
| \$PREVIEW_IMAGE\$    | Current system\'s preview image              |
+----------------------+----------------------------------------------+
| \$FLYER_IMAGE\$      | Current system\'s flyer image                |
+----------------------+----------------------------------------------+
| \$CABINET_IMAGE\$    | Current system\'s cabinet image              |
+----------------------+----------------------------------------------+
| \$CONTROLLER_IMAGE\$ | Current system\'s controller image           |
+----------------------+----------------------------------------------+
| \$MARQUEE_IMAGE\$    | Current system\'s marquee image              |
+----------------------+----------------------------------------------+
| \$LOGO_IMAGE\$       | Alias for \$MARQUEE_IMAGE\$                  |
+----------------------+----------------------------------------------+
| \$TITLE_IMAGE\$      | Current system\'s title image                |
+----------------------+----------------------------------------------+
| \$PCB_IMAGE\$        | Current system\'s PCB image                  |
+----------------------+----------------------------------------------+
| \$GHOST_IMAGE\$      | Path to the Ghostbusters logo (if an image   |
|                      | wasn\'t found, its file URL will be same as  |
|                      | the value of this macro, so you can use it   |
|                      | to check image validity)                     |
+----------------------+----------------------------------------------+
| \$VIDEO_SNAP_URL\$   | The complete file URL to the video snap      |
|                      | (empty when there is no video snap)          |
+----------------------+----------------------------------------------+
| \$VIDEO_THUMBNAIL\$  | Path to the general video thumbnail image    |
+----------------------+----------------------------------------------+

DAT info sources:

+-------------------------+-------------------------------------------+
| Macro\                  | Description\                              |
| \-\-\--                 | \-\-\--                                   |
+:========================+:==========================================+
| \$GAME_INFO\$           | Machine info DB entry (from MAME          |
|                         | history.dat / MESS sysinfo.dat) \--       |
|                         | **note that this macro isn\'t suitable    |
|                         | for use within \<script\>\'s, so if you   |
|                         | need to get the data inside a JavaScript  |
|                         | section use                               |
|                         | [*qmc2NEO.systemInfo()                    |
|                         | *](#DAT-info_access_functions "wikilink") |
|                         | instead**                                 |
+-------------------------+-------------------------------------------+
| \$GAME_INFO_STATUS\$    | Status of the machine info DB entry (OK / |
|                         | NO_DATA)                                  |
+-------------------------+-------------------------------------------+
| \$MACHINE_INFO\$        | Alias for \$GAME_INFO\$                   |
+-------------------------+-------------------------------------------+
| \$MACHINE_INFO_STATUS\$ | Alias for \$GAME_INFO_STATUS\$            |
+-------------------------+-------------------------------------------+
| \$EMU_INFO\$            | Emulator info DB entry (from MAME         |
|                         | mameinfo.dat / MESS messinfo.dat) \--     |
|                         | **note that this macro isn\'t suitable    |
|                         | for use within \<script\>\'s, so if you   |
|                         | need to get the data inside a JavaScript  |
|                         | section use                               |
|                         | [*qmc2NEO.emuInfo()                       |
|                         | *](#DAT-info_access_functions "wikilink") |
|                         | instead**                                 |
+-------------------------+-------------------------------------------+
| \$EMU_INFO_STATUS\$     | Status of the emulator info DB entry (OK  |
|                         | / NO_DATA)                                |
+-------------------------+-------------------------------------------+

General macros:

+----------------------+-----------------------------------------------------+
| Macro\               | Description\                                        |
| \-\-\--              | \-\-\--                                             |
+:=====================+:====================================================+
| \$GUI_LANGUAGE\$     | The GUI\'s current language setting (us, de, \...)  |
+----------------------+-----------------------------------------------------+
| \$EMULATOR_VARIANT\$ | The emulator variant (MAME or SDLMAME)              |
+----------------------+-----------------------------------------------------+
| \$EMULATOR_TYPE\$    | The current emulator type (always MAME since v0.52) |
+----------------------+-----------------------------------------------------+

See the file `data/gmn/template.html` as an example template.

### Software-notes template macros {#software_notes_template_macros}

Macros for data from the software-list:

+---------------------------+-----------------------------------------+
| Macro\                    | Description\                            |
| \-\-\--                   | \-\-\--                                 |
+:==========================+:========================================+
| \$SOFTWARE_TITLE\$        | Software\'s title                       |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_NAME\$         | Software\'s name / ID                   |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_PARENT_ID\$    | Parent software\'s name / ID (empty     |
|                           | string if there is no parent)           |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_LIST\$         | Software-list this software is from     |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_PUBLISHER\$    | Publisher of this software              |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_YEAR\$         | Year this software was published        |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_SUPPORTED\$    | Software support status                 |
|                           | (`<i>`{=html}yes`</i>`{=html},          |
|                           | `<i>`{=html}no`</i>`{=html} or          |
|                           | `<i>`{=html}partially`</i>`{=html} /    |
|                           | translated)                             |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_SUPPORTED_UT\$ | Software support status                 |
|                           | (`<i>`{=html}yes`</i>`{=html},          |
|                           | `<i>`{=html}no`</i>`{=html} or          |
|                           | `<i>`{=html}partially`</i>`{=html} /    |
|                           | untranslated)                           |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_INFO\$         | Software info DB entry (from            |
|                           | history.dat), see [`<i>`{=html}software |
|                           | information`</i>`{=h                    |
|                           | tml}](#Software_information "wikilink") |
|                           | \-- **note that this macro isn\'t       |
|                           | suitable for use within \<script\>\'s,  |
|                           | so if you need to get the data inside a |
|                           | JavaScript section use                  |
|                           | [*qmc2NEO.softwareInfo()*]              |
|                           | (#DAT-info_access_functions "wikilink") |
|                           | instead**                               |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_INFO_STATUS\$  | Status of the software info DB entry    |
|                           | (`<i>`{=html}OK`</i>`{=html} /          |
|                           | `<i>`{=html}NO_DATA`</i>`{=html})       |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_STATUS\$       | The software-set\'s status              |
|                           | (translated), see [`<i>`{=html}software |
|                           | states`</i>`{=html}](#Meaning_          |
|                           | of_ROM-_and_software-states "wikilink") |
+---------------------------+-----------------------------------------+
| \$SOFTWARE_STATUS_UT\$    | The software-set\'s status              |
|                           | (untranslated), see                     |
|                           | [`<i>`{=html}software                   |
|                           | states`</i>`{=html}](#Meaning_          |
|                           | of_ROM-_and_software-states "wikilink") |
+---------------------------+-----------------------------------------+

Image macros:

+-----------------------+---------------------------------------------+
| Macro\                | Description\                                |
| \-\-\--               | \-\-\--                                     |
+:======================+:============================================+
| \$SOFTWARE_SNAPSHOT\$ | Absolute path to the software-snapshot      |
+-----------------------+---------------------------------------------+
| \$GHOST_IMAGE\$       | Path to the Ghostbusters logo (if an image  |
|                       | wasn\'t found, its file URL will be same as |
|                       | the value of this macro, so you can use it  |
|                       | to check image validity)                    |
+-----------------------+---------------------------------------------+

General macros:

+----------------------+-----------------------------------------------------+
| Macro\               | Description\                                        |
| \-\-\--              | \-\-\--                                             |
+:=====================+:====================================================+
| \$GUI_LANGUAGE\$     | The GUI\'s current language setting (us, de, \...)  |
+----------------------+-----------------------------------------------------+
| \$EMULATOR_VARIANT\$ | The current emulator variant (MAME or SDLMAME)      |
+----------------------+-----------------------------------------------------+
| \$EMULATOR_TYPE\$    | The current emulator type (always MAME since v0.52) |
+----------------------+-----------------------------------------------------+

See the file `data/swn/template.html` as an example template.

### Example templates {#example_templates}

For a complete template example which utilizes all the aforementioned
features see `trunk/data/gmn/template.html` in the [SVN source
tree](http://sourceforge.net/p/qmc2/code) which is the default template
for system-notes.

A less feature-rich example for software-notes can be found in
`trunk/data/swn/template.html`.

## Launching emulators {#launching_emulators}

Emulators are started by QMC2 when either an item in one of the machine
lists is *activated* (i.e. when Enter/Return is pressed or an item is
double-clicked with the mouse) or a corresponding menu-action is
triggered (i.e. *Machine* -\> *Play* is triggered via the menu).

The way an emulator is launched by QMC2\'s depends on the *mode* the GUI
is currently in:

-   The default behavior is to spawn a new process for the emulator and
    start it with command line arguments built from its current
    configuration, passing the ID of the machine in question.
-   In case one of the *Devices* or *Software lists* tabs is the
    currently in use, the emulator will additionally be passed arguments
    to *mount* the specified files or launch the given software.

You\'ll find detailed information about all emulators launched and
controlled by QMC2 in the front-end log:

`11:59:18.417: starting emulator #0, command = mame64 -noreadconfig -verbose -skip_gameinfo <...> -nomaximize mario`\
`11:59:18.470: emulator #0 started, PID = 15945, running emulators = 1`\
`11:59:25.422: emulator #0 finished, exit code = 0 (no error), exit status = normal, remaining emulators = 0`

On X11 and Windows platforms, QMC2 also allows for *embedding* of
emulator windows. Embedding means that the emulator window will get part
of QMC2\'s UI \-- and because that\'s totally platform-dependent (and
slightly *hacky*), it has some restrictions. However, for the most part
it *just works*:

  ------------------------------------------------------------------------------
  ![Embedded emulator](Embedded-emulator.png "Embedded emulator"){width="800"}
  ------------------------------------------------------------------------------

Emulator embedding causes a few more messages in the front-end log:

`12:15:41.601: starting emulator #0, command = mame64 -noreadconfig -verbose -skip_gameinfo <...> -nomaximize mario`\
`12:15:41.650: emulator #0 started, PID = 16156, running emulators = 1`\
`12:15:42.062: embedding emulator #0, window ID = 0x2200010`\
`12:15:42.160: emulator #0 embedded, window ID = 0x2200010`\
`12:15:47.379: emulator #0 finished, exit code = 0 (no error), exit status = normal, remaining emulators = 0`

### Foreign emulators / foreign IDs {#foreign_emulators_foreign_ids}

This optional view will only be shown \-- as part of [component
`<b>`{=html}(1)`</b>`{=html}](#Components "wikilink") \-- when at least
one foreign emulator has been registered. If `<i>`{=html}custom
IDs`</i>`{=html} (used to launch the foreign emulator with the
machine/program specified) were set up as well, those will be included
as sub-items of the respective foreign emulator.

  --------------------------------------------------------------------------------
  ![Foreign emulators view](Foreign-emulators-view.png "Foreign emulators view")
  --------------------------------------------------------------------------------

Both the foreign emulator entries (top-level items) as well as their
registered foreign machine/program IDs (sub-items) are
`<i>`{=html}launchable`</i>`{=html}, so you can also start the foreign
emulator without passing a machine/program on the command line.

For details on setting up foreign emulators, please see the [foreign
emulator registration
section](#Additional_.28foreign.29_emulators "wikilink").

### Arcade mode {#arcade_mode}

For those who want to go `<i>`{=html}straight into the
games`</i>`{=html} there\'s a new graphical non-desktop mode called
`<i>`{=html}QMC2 Arcade`</i>`{=html} which is a
[QML](http://en.wikipedia.org/wiki/QML) based approach to presenting an
optionally filtered machine list and launching emulators in the same
smart way that you\'re used to with QMC2.

To accomplish that, a Qt/C++ back-end is used which implements all the
`<i>`{=html}dirty`</i>`{=html} stuff around emulator configuration,
process & settings management, machine list loading, searching items in
the machine list and providing related images or emulator-/machine-infos
to the QML scene. The Qt/C++ \<=\> QML/JavaScript interface is mainly
`<i>`{=html}property`</i>`{=html} based, but the QML themes can also
call certain `<i>`{=html}invokable`</i>`{=html} methods (aka
`<i>`{=html}slots`</i>`{=html}) of their controlling Qt/C++ object
(`<i>`{=html}TweakedQmlApplicationViewer`</i>`{=html}), which is exposed
to QML/JavaScript under the name `viewer` (detailed information about
writing QML themes for QMC2 Arcade can be found on a [separate
page](Writing_QML_themes_for_QMC2_Arcade "wikilink")).

QMC2 Arcade usually loads within just a few seconds and is by far
`<i>`{=html}less bloated`</i>`{=html} than the main GUI, trimmed to
what\'s absolutely required \-- but although it\'s `<b>`{=html}designed
to run stand-alone`</b>`{=html}, you must start QMC2\'s main GUI at
least once prior to using QMC2 Arcade, because some of the [file
caches](#Cache_files_.2F_folders "wikilink") need to be created first
(QMC2 Arcade doesn\'t take care of this itself, which is one of the
reasons why it\'s so much faster). Also, you cannot change the emulator
configuration from within QMC2 Arcade. So whenever you want to make
modifications to a machine\'s emulator configuration (or the global
emulator setup) you have to do this through QMC2\'s main GUI.

The main GUI also has a corresponding dialog for setting up all relevant
back-end options, for producing a filtered machine list used exclusively
by QMC2 Arcade (optional) or to freely map keys/key-sequences and
joystick-functions to `<i>`{=html}hard-coded`</i>`{=html} theme-specific
key-sequences (also optional):

  ------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------
  ![General settings](Arcade-mode-setup-general.png "General settings"){width="200"}   ![Machine list filter](Arcade-mode-setup-filter.png "Machine list filter"){width="200"}   ![Key-sequence mapper](Arcade-mode-setup-keys.png "Key-sequence mapper"){width="200"}   ![Joystick-function mapper](Arcade-mode-setup-joy.png "Joystick-function mapper"){width="200"}
  ------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------

For graphics and animations to perform nicely, a decent/modern graphics
card and `<b>`{=html}good`</b>`{=html} OpenGL drivers are strongly
recommended! So when available, please set `<i>`{=html}graphics
system`</i>`{=html} to `<i>`{=html}opengl`</i>`{=html} ([OpenGL 2.x and
above](http://en.wikipedia.org/wiki/OpenGL#OpenGL_2.0)),
`<i>`{=html}opengl1`</i>`{=html} ([OpenGL
1.x](http://en.wikipedia.org/wiki/OpenGL#OpenGL_1.1)) or
`<i>`{=html}openvg`</i>`{=html}
([OpenVG](http://en.wikipedia.org/wiki/OpenVG))! Otherwise keep the
default setting of `<i>`{=html}raster`</i>`{=html} (the value
`<i>`{=html}native`</i>`{=html} is usually the worst performing one and
is thus not recommended, but it should at least work as `<i>`{=html}last
resort`</i>`{=html} \-- however, depending on the operating system and
the graphics sub-system in use, this is often the same as
`<i>`{=html}raster`</i>`{=html} effectively).

#### Command line arguments {#command_line_arguments}

Starting `<i>`{=html}QMC2 Arcade`</i>`{=html} doesn\'t actually require
any command line arguments unless you want to use a customized
configuration path or overwrite some of the stored settings.

Available CLI options (values enclosed in \[..\] are the defaults):

`Usage: qmc2-arcade [-theme <theme>] [-console <type>] [-graphicssystem <engine>] [-language <lang>]`\
`                   [-video <vdo>] [-config_path <path>] [-fullscreen] [-windowed] [-nojoy] [-joy <index>]`\
`                   [-debugjoy] [-debugkeys] [-debugqt] [-h|-?|-help]`\
\
`Option           Meaning                Possible values ([..] = default)`\
`---------------  ---------------------  --------------------------------------------------`\
`-theme           Theme selection        [ToxicWaste], darkone`\
`-console         Console type           [terminal], window, window-minimized, none`\
`-graphicssystem  Graphics engine        raster, native, opengl, opengl1, [opengl2], openvg`\
`-language        Language selection     de, el, es, fr, it, pl, pt, ro, sv, [us]`\
`-video           Video snap support     [on], off`\
`-config_path     Configuration path     [/home/rene/.qmc2], ...`\
`-fullscreen      Full screen display    N/A`\
`-windowed        Windowed display       N/A`\
`-nojoy           Disable joystick       N/A`\
`-joy             Use given joystick     SDL joystick index number [0]`\
`-debugjoy        Debug joy-mapping      N/A`\
`-debugkeys       Debug key-mapping      N/A`\
`-debugqt         Log Qt debug messages  N/A`\
\
`<font size="-4">`{=html}`<b>`{=html}`(QMC2 Arcade 0.187+)``</b>`{=html}`</font>`{=html}

Besides that, you can change the default values for the back-end
settings `<i>`{=html}theme`</i>`{=html},
`<i>`{=html}console`</i>`{=html},
`<i>`{=html}graphicssystem`</i>`{=html},
`<i>`{=html}language`</i>`{=html} and `<i>`{=html}video`</i>`{=html}
from within `<i>`{=html}QMC2 Arcade`</i>`{=html} itself, provided the
chosen theme supports it, or through the arcade mode setup dialog\'s
`<i>`{=html}General settings`</i>`{=html} tab in QMC2\'s main GUI (see
above). The setting for `<i>`{=html}language`</i>`{=html} is a
`<b>`{=html}shared`</b>`{=html} setting used by QMC2 Arcade and the main
GUI.

Note that changed back-end default options will require a restart of
QMC2 Arcade to take effect. Specifying them on the command line will
overwrite the current defaults temporarily, but will not change their
stored default values.

For Linux/UNIX and Mac OS X, see also the [qmc2-arcade
man-page](Media:_qmc2-arcade.pdf "wikilink").

#### `<i>`{=html}ToxicWaste`</i>`{=html} theme {#toxicwaste_theme}

`<b>`{=html}Screen shots`</b>`{=html}

  -------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  ![Cabinet view (front)](Arcade-toxicwaste-cabinet.png "Cabinet view (front)"){width="300"}   ![Slider settings / manual cabinet zoom & positioning](Arcade-toxicwaste-sliders.png "Slider settings / manual cabinet zoom & positioning"){width="300"}   ![Machine-card (back)](Arcade-toxicwaste-gamecard.png "Machine-card (back)"){width="300"}
  -------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------

`<b>`{=html}Usage instructions`</b>`{=html}

-   The cabinet image on the left displays the in-game
    `<i>`{=html}preview`</i>`{=html} image of the currently selected
    machine from the machine-list, which is displayed in the
    `<i>`{=html}flickable`</i>`{=html} item-list on the right.
    -   Visible machine items can either be mouse-left-clicked to make
        them the current item, or you can select the current machine by
        pressing `<i>`{=html}Up`</i>`{=html},
        `<i>`{=html}Down`</i>`{=html}, `<i>`{=html}PageUp`</i>`{=html}
        or `<i>`{=html}PageDown`</i>`{=html} on the keyboard.
    -   Pressing `<i>`{=html}End`</i>`{=html} or
        `<i>`{=html}Home`</i>`{=html} on the keyboard will position the
        list at its end or beginning, respectively.
    -   The list can also be `<i>`{=html}flicked`</i>`{=html} by either
        dragging it with the mouse or by rolling the mouse-wheel to
        position the currently displayed content.
    -   The up-most visible item is the current item (which is
        highlighted slightly to indicate this), and the list will always
        be moved so that the current item is shown in that area.
-   When you mouse-left-click the cabinet\'s upper/lower or left/right
    areas to `<i>`{=html}push`</i>`{=html} the cabinet it will
    `<i>`{=html}flip`</i>`{=html} in the given direction, showing the
    machine-card on the `<i>`{=html}back-side`</i>`{=html}. Clicking it
    again will flip back to the front-side (cabinet).
-   The menu-bar in the bottom area of the scene will allow you to
    search for machines: mouse-left-click into the search-box in the
    center, then enter the sub-string to search for, optionally
    including wild-card characters such as `*` or `?`.
    -   Every time you press `<i>`{=html}Enter`</i>`{=html} or
        `<i>`{=html}Return`</i>`{=html} on the keyboard (while the
        search-box has input focus, indicated by a blinking cursor) or
        mouse-left-click on the magnifying glass icon left of the
        search-box, the next matching item (if any) will be made the
        `<i>`{=html}current item`</i>`{=html}, automatically wrapping
        around when no more matches follow for the rest of the list.
    -   Mouse-left-clicking the icon right of the search-box will clear
        its text.
-   Mouse-left-clicking the arrow icon in the bottom-left corner will
    hide/show the menu-bar. When enabled, an FPS counter is displayed
    next to it (only when the menu-bar is visible).
-   On the right of the menu-bar you\'ll find click-able icons for
    opening the preferences dialog, for switching between full-screen
    and windowed display (also available through pressing
    `<i>`{=html}Alt+Enter`</i>`{=html} or `<i>`{=html}F11`</i>`{=html}
    on the keyboard) and for exiting the application.
-   Pressing `<i>`{=html}Enter`</i>`{=html} or
    `<i>`{=html}Return`</i>`{=html} on the keyboard (while input focus
    isn\'t used otherwise), mouse-left-double-clicking an item in the
    machine list or mouse-left-clicking the colored machine-start button
    in the top-left corner of the scene will launch the emulator with
    the selected machine.
    -   The color of the machine-start button will change according to
        the ROM state of the currently selected machine.
-   The preferences dialog will allow you to change
    `<i>`{=html}Switches`</i>`{=html} (enable/disable animations and
    effects, auto-position/-scale cabinet, etc.),
    `<i>`{=html}Sliders`</i>`{=html} (ranges for manually
    positioning/scaling the cabinet and for changing some of the opacity
    settings) and `<i>`{=html}Backend`</i>`{=html} default options,
    which require a restart of QMC2 Arcade to take effect.
-   Manual vs. automatic cabinet positioning/scaling:
    -   When automatic positioning/scaling is deactivated (on the
        `<i>`{=html}Switches`</i>`{=html} tab of the preferences
        dialog), you can zoom the cabinet in/out either by using the
        `<i>`{=html}Cabinet zoom`</i>`{=html} slider on the
        `<i>`{=html}Sliders`</i>`{=html} tab, or by rolling the
        mouse-wheel when the pointer is over the cabinet image. Pressing
        `<i>`{=html}Shift`</i>`{=html} on the keyboard will make it use
        smaller/smoother zoom in/out steps. Note that the zoom-level is
        a `<i>`{=html}relative`</i>`{=html} value, that is, some
        automatic scaling takes place as well depending on the current
        resolution and aspect ratio.
    -   Manual positioning can be done by either using the
        `<i>`{=html}Cabinet X/Y center offset`</i>`{=html} sliders on
        the `<i>`{=html}Sliders`</i>`{=html} tab of the preferences
        dialog, or by pressing `<i>`{=html}Ctrl`</i>`{=html} (Y) and/or
        `<i>`{=html}Alt`</i>`{=html} (X) and rolling the mouse-wheel
        up/down at the same time (while the mouse pointer is over the
        cabinet image). Pressing `<i>`{=html}Shift`</i>`{=html} as well
        \-- together with `<i>`{=html}Ctrl`</i>`{=html} and/or
        `<i>`{=html}Alt`</i>`{=html}, but `<b>`{=html}after`</b>`{=html}
        pressing them \-- will make it use smaller/smoother positioning
        steps.
    -   Note that the center position changes whenever the resolution
        changes (as do the available X/Y offset ranges, which also adapt
        to the current zoom level). So manual positioning/scaling of the
        cabinet image will most likely only fit for a specific
        resolution. You will need to adjust it whenever the screen
        dimensions change.

`<b>`{=html}Notes`</b>`{=html}

-   The `<i>`{=html}ToxicWaste`</i>`{=html} theme makes use of a
    `<i>`{=html}fragment shader`</i>`{=html} to draw a radial
    wave-effect on the background. This assumes (and requires) that your
    OpenGL drivers are \"clean and modern\" (OpenGL 2.0 is the absolute
    minimum \-- hardware & driver quality may vary, though)!
-   It\'s recommended that you keep the setting `<i>`{=html}Auto-stop
    animation and wave effect`</i>`{=html} enabled (see
    `<i>`{=html}Switches`</i>`{=html} tab in the preferences dialog)!
    This will effectively cause QMC2 Arcade to use just minimal CPU
    resources while emulators are running (and you\'ll notice that by an
    FPS drop to 0-1, which is actually `<b>`{=html}good`</b>`{=html}
    rather than a problem here). Of course, you can also disable both
    the bubble animation and the radial wave effect completely if you
    like.

#### `<i>`{=html}darkone`</i>`{=html} theme {#darkone_theme}

`<b>`{=html}Screen shots`</b>`{=html}

  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------
  ![Preferences](Arcade-darkone-preferences.png "Preferences"){width="300"}   ![Machine data navigator](Arcade-darkone-game-data-navigator.png "Machine data navigator"){width="300"}   ![Cabinet-only view](Arcade-darkone-cabinet-only.png "Cabinet-only view"){width="300"}
  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------

`<b>`{=html}Usage instructions`</b>`{=html}

-   Zooming is controlled by mouse-wheel-scrolling over (most parts) of
    the cabinet image, or via the slider control in the preferences
    menu.
    -   Note that zooming is also affected by window resizing.
-   Mouse-left-clicking the cabinet\'s little machine-start buttons or
    its grid, or the machine-button on the toolbar, or hitting
    `<i>`{=html}Return`</i>`{=html} or `<i>`{=html}Enter`</i>`{=html},
    will launch the currently selected title (=\> note 1).
-   Mouse-double-left-clicking a title on the list will select and
    launch that title (=\> note 1).
-   The toolbar menu auto-hides by default (=\> note 2). Position the
    mouse cursor on the bottom few pixels of the window to unhide it.
-   Mouse-double-left-clicking the arcade screen will reveal the machine
    data navigator.
    -   Navigate images / info by mouse-left-clicking the arrows.
    -   Mouse-left-click on the buttons marked
        `<b>`{=html}1`</b>`{=html} or `<b>`{=html}2`</b>`{=html} to set
        the current data item (eg. `<i>`{=html}preview`</i>`{=html}) to
        be the primary / secondary source of display data.
    -   Mixing image and info data types as primary / secondary sources
        will result in text overlaying the image.
    -   Info on the screen is scrollable by mouse-left-down followed by
        mouse-move (aka `<i>`{=html}flicking`</i>`{=html}), as is the
        machine list.
-   If the `<i>`{=html}flash effect`</i>`{=html} is enabled, you can hit
    `<i>`{=html}Escape`</i>`{=html} to immediately back out of the
    pending machine launch.
-   Hitting `<i>`{=html}Ctrl+Q`</i>`{=html} or mouse-left-clicking the
    red `<i>`{=html}X`</i>`{=html} in the bottom-right corner of the
    toolbar menu quits the application.

Note 1: not when the preferences menu is open\
Note 2: not when the FPS counter is enabled

### Demo mode {#demo_mode}

A feature originally created for MAME cabinet users is the so called
*demo mode* which will launch random sets from a filtered list of
machines in a mode suitable for demo purposes:

  ------------------------------------------------------
  ![Demo mode dialog](Demomode.png "Demo mode dialog")
  ------------------------------------------------------

Choose the ROM states that machines should have to be included in the
demo through the *ROM state filter*, select the minimum *driver status*
of a set to be eligible for the demo, optionally specify a
filter-expression for set-names/-IDs ([Qt regular expression
syntax](http://doc.qt.io/qt-4.8/qregexp.html#introduction), leave empty
to **not** filter by name) and/or restrict the machine categories by
selecting / deselecting the ones you want / don\'t want through the
*category filter* - or alternatively, enable the *Tagged* option to only
pick machines from sets that have been
[tagged](#Tagging_and_batch-processing "wikilink"), or the *Favorites*
option to only use machines that are included in the favorites list.
Finally, when the *Parents* switch is activated only parent sets will be
included, omitting all clones.

The emulator will basically be launched in the same way (and with the
same setup) as it would normally be started in *game mode*, but for
convenience there\'s a subset of relevant options you can overwrite in
demo-mode (*Full screen*, *Maximized* and *Embedded*).

*Seconds to run* is the time in seconds each emulator will run the
emulation; it will exit automatically afterwards \-- note that this is
**not** *real time* but *emulation time*!

The value of *Pause* is the (real) time in seconds the demo-mode will
pause between each launch of the emulator. This gives you the ability to
*stop* the demo between emulator runs even if using full screen mode
(the minimum pause time is one second).

Click the big *Run demo* button to start the actual demo. After
filtering the available sets according to your current filter settings,
emulators will be launched randomly - or, if the *Sequential* option has
been set, one after the other, sorted by set-name/-ID in ascending
order. The text of the button will change to *Stop demo* while the
demo-mode is active, so clicking it will now stop any running emulator
launched in demo-mode and end the automatic emulation launch.

The *Close* button closes the dialog (as the name suggests) and issues a
*stop* if the demo-mode is currently active.

## Configuration

QMC2 has implemented a fairly complex but smart configuration concept
based on Qt\'s [QSettings
class](http://doc.qt.io/qt-4.8/qsettings.html).

It\'s capable of saving and restoring nearly any aspect of your local
front-end and emulator setup in/from just one ini-file. However, QMC2
also creates a number of [`<i>`{=html}cache
files`</i>`{=html}](#Cache_files_.2F_folders "wikilink") and
automatically stores all of them below the same configuration path,
together with the ini-file (you shouldn\'t change that, though you can).

### Command line arguments {#command_line_arguments_1}

Usage example (for Linux/UNIX and Mac OS X, the binary is called
`qmc2-mame.exe` on Windows):

`$ qmc2-sdlmame [-config_path <config_path>] [-cc] [-tc] [-r] [-h|-?|-help] [qt_arguments]`

Arguments in detail:

-   `<i>`{=html}-config_path`</i>`{=html}: See [configuration
    path](The_'ultimate'_guide_to_QMC2#Configuration_path "wikilink")
    below!
-   `<i>`{=html}-cc`</i>`{=html}: When this CLI option is specified, all
    [emulator caches](#Cache_files_.2F_folders "wikilink") will be
    cleared (removed) before the application actually starts up. This is
    useful whenever the emulator version doesn\'t change and QMC2 can\'t
    figure out that it\'s time to update the caches because of this (so
    this mainly applies to those users that are often updating their
    MAME installation from the [public SVN
    repository](http://mamedev.org/?p=373)).
-   `<i>`{=html}-tc`</i>`{=html}: Specifying this option on the command
    line will perform a `<i>`{=html}template check`</i>`{=html} against
    the current default emulator (if set), printing its output to
    `<i>`{=html}stdout`</i>`{=html}, and exit before actual start-up
    occurs.
-   `<i>`{=html}-r`</i>`{=html}: The *reconfigure* option will rerun the
    setup wizard / welcome dialog before starting. This allows you to
    update or correct the most important emulator settings in an easy
    way.
-   `<i>`{=html}-h\|-?\|-help`</i>`{=html}: Shows a brief command line
    usage help.
-   `<i>`{=html}qt_arguments`</i>`{=html}: See the [QApplication class
    reference](http://doc.qt.io/qt-4.8/qapplication.html#QApplication)
    for details on what `<i>`{=html}Qt arguments`</i>`{=html} are
    available (note, however, that some of these arguments are useless
    since QMC2 will overwrite them with its saved ini-settings).

For Linux/UNIX and Mac OS X, see also the [qmc2
man-page](Media:_qmc2-main-gui.pdf "wikilink").

### Configuration path {#configuration_path}

When the `-config_path` command line argument is specified, QMC2 will
use this directory instead of its default configuration path, a.k.a.
`<i>`{=html}dot-path`</i>`{=html} (see configuration notes below).

Note that whenever you change the dot-path by setting this option, it\'s
in your responsibility to copy/move the data to its desired place prior
to starting QMC2, otherwise QMC2 will start over with a fresh and
unconfigured setup (which may as well be a
`<i>`{=html}wanted`</i>`{=html} behavior, though). Also, any settings
that may have inherited the previous dot-path will have to be changed
manually (by editing the file `<dot-path>/qmc2.ini`).

In case you\'re unsure what the default configuration path (or
`<i>`{=html}dot-path`</i>`{=html}) actually `<b>`{=html}is`</b>`{=html},
its value is shown in the command line usage help:

`$ qmc2-sdlmame -h`\
`Usage: qmc2-sdlmame [-config_path <config_path>] [-cc] [-tc] [-r] [-h|-?|-help] [qt_arguments]`\
\
`-config_path    Use specified configuration path (default: `**`/home/rene/.qmc2`**`)`\
`-cc             Clear all emulator caches before starting up`\
`-tc             Check the emulator configuration template and exit`\
`-r              Reconfigure (runs the setup wizard before starting)`\
`-h|-?|-help     Show this help text and exit`

`<b>`{=html}Notes on the configuration of QMC2`</b>`{=html}

UNIX and Mac OS X:

-   The user\'s configuration file will be stored as `~/.qmc2/qmc2.ini`
    on UNIX, or as `~/Library/Application Support/qmc2/qmc2.ini` on Mac
    OS X.
-   A system-wide default configuration can be used to pre-configure any
    settings for all of your users (common paths: `/etc/qmc2/qmc2.ini`
    on UNIX, or `/Library/Application Support/qmc2/qmc2.ini` on Mac OS
    X).

Windows:

-   The user\'s configuration file will be stored as
    `%USERPROFILE%\.qmc2\qmc2.ini` on Windows.
-   A system-wide default configuration for all users isn\'t supported
    (yet).
-   All paths need to be specified POSIX-like, that is backslashes
    (\"\\\", Windows) become forward slashes or double back-slashes
    (\"/\" or \"\\\\\", POSIX) within QMC2 \-- so don\'t be surprised
    when you see paths like C:/some/directory or C:\\\\some\\\\directory
    (instead of C:\\some\\directory) in QMC2, because that\'s how it\'s
    supposed to look like! The only exception is the command displayed
    on the [emulator control panel](#Emulator_control_panel "wikilink")
    (and in the [front-end log](#Front-end_log "wikilink")) because it
    may be copied to clipboard and be reused on the command line
    directly (which wouldn\'t work with forward slashes on Windows as
    they are interpreted as argument-separators).

All platforms:

-   If no configuration can be found for a specific option, hard-coded
    default values will be used for all front end settings (see code
    ![Smile :)!](Smiley.png "Smile :)!"){width="16"}); default values
    for the emulator configuration are read from the current XML
    template (default paths:
    `/usr/local/share/qmc2/opt/<EMULATOR>/template.xml` on UNIX,
    `/Library/Application Support/qmc2/opt/<EMULATOR>/template.xml` on
    Mac OS X, and `data\opt\<EMULATOR>\template.xml` on Windows).
-   If the path to the emulator\'s executable file has not been set
    (yet), QMC2 will assume that you are starting it for the first time
    (your setup is considered `<i>`{=html}incomplete`</i>`{=html} as
    long as this option hasn\'t been set).
-   You `<i>`{=html}can`</i>`{=html} change the file
    `<dot-path>/qmc2.ini` manually with any editor at your own risk \--
    but make sure you `<b>`{=html}only do this when QMC2 is not
    currently running`</b>`{=html} and take care (i.e. create backups)!
-   **The configuration path is also used as the default location for
    storing a number of [cache
    files](#Cache_files_.2F_folders "wikilink"). Since reading these
    files (or databases) has direct impact on the start-up performance,
    make sure to place it on the fastest media available (i.e. an
    SSD)!**

### Configuration backup / restore {#configuration_backup_restore}

Actually, all you need to restore an old QMC2 setup is a copy of its
`<i>`{=html}qmc2.ini`</i>`{=html} file!

But in order to avoid useless recreation of the [`<i>`{=html}cache
files`</i>`{=html}](#Cache_files_.2F_folders "wikilink") and/or losing
your personal `<i>`{=html}user data`</i>`{=html} (i. e. ranks and
favorites), we recommend to always backup / restore the
`<b>`{=html}complete`</b>`{=html} QMC2 configuration path (or
`<i>`{=html}dot-path`</i>`{=html}) by copying or archiving its contents
to a safe place.

Following you\'ll find some examples for the creation of backup-archives
from the command line.

#### Linux / UNIX examples {#linux_unix_examples}

`$ mkdir -p ~/Backup`\
`$ zip -9 -r ~/Backup/qmc2-cfg-backup.zip ~/.qmc2`

or

`$ mkdir -p ~/Backup`\
`$ tar -czpf ~/Backup/qmc2-cfg-backup.tgz ~/.qmc2`

#### Mac OS X examples {#mac_os_x_examples}

`$ mkdir -p ~/Backup`\
`$ zip -9 -r ~/Backup/qmc2-cfg-backup.zip "~/Library/Application Support/qmc2"`

or

`$ mkdir -p ~/Backup`\
`$ tar -czpf ~/Backup/qmc2-cfg-backup.tgz "~/Library/Application Support/qmc2"`

#### Windows examples {#windows_examples}

If you\'re not using some file-browser GUI (like `<i>`{=html}Total
Commander`</i>`{=html}) to accomplish that, you can use `zip.exe` or
`7za.exe` from the QMC2 installation folder:

`c:\QMC2>md c:\Backup`\
`c:\QMC2>zip.exe -9 -r c:\Backup\qmc2-cfg-backup.zip c:\Users\MyUser\.qmc2`

or

`c:\QMC2>md c:\Backup`\
`c:\QMC2>7za.exe a -r0 c:\Backup\qmc2-cfg-backup.7z c:\Users\MyUser\.qmc2`

### Front end setup {#front_end_setup}

The following sections try to explain all front-end related settings
that can be modified through the main setup dialog (select
`<i>`{=html}Tools`</i>`{=html} -\> `<i>`{=html}Options`</i>`{=html} from
the menu). However, there are also a number of
`<i>`{=html}implicit`</i>`{=html} settings and options that are set
through their corresponding widgets, which can thus not be customized
here.

#### GUI

  ----------------------------------------------------------
  ![GUI settings](Options-frontend-gui.png "GUI settings")
  ----------------------------------------------------------

Options, meaning and usage:

-   `<i>`{=html}Language`</i>`{=html}: select the GUI\'s language (this
    setting requires a restart of QMC2 in order to take effect)
-   `<i>`{=html}GUI style`</i>`{=html}: choose a Qt built-in or plugin
    style for the GUI
-   `<i>`{=html}Style sheet`</i>`{=html}: select a Qt style-sheet for
    further `<i>`{=html}theming`</i>`{=html} of the GUI (see [compatible
    Qt style-sheets](http://qmc2.batcom-it.net/index.php/style-sheets/))
    \-- note that the use of a style-sheet and a modified color-palette
    (see below) are mutually exclusive, that is you can\'t (or
    shouldn\'t) use both at the same time
-   `<i>`{=html}Application/log font`</i>`{=html}: select the fonts the
    GUI should use (we recommended to use a mono-spaced font for the
    logs)
-   `<i>`{=html}Front-end/emulator log size`</i>`{=html}: maximum number
    of lines kept in the GUI\'s log widgets
-   `<i>`{=html}Image cache size`</i>`{=html}: maximum size of the
    (in-memory) image cache
-   `<i>`{=html}Component setup`</i>`{=html}: click this button to setup
    the order and visibility of all features in all three major [GUI
    components](#Components "wikilink") (see the screen shot in the
    [machine-specific detail
    section](#Machine_specific_details "wikilink") - a.k.a. *component
    2* - for an example)
-   `<i>`{=html}Tool-bar`</i>`{=html}: this button opens the (pretty
    much self-explanatory) tool-bar customization dialog
-   `<i>`{=html}Scaled preview/flyer/etc.`</i>`{=html}: scale all images
    to fit the widget size (or use original image sizes)?
-   `<i>`{=html}Smooth scaling`</i>`{=html}: scale images
    `<i>`{=html}smoothly`</i>`{=html} (a bit slower, but nicer)?
-   `<i>`{=html}Retry loading images`</i>`{=html}: try reloading images
    that weren\'t found before (while that information is still cached)?
-   `<i>`{=html}Parent image / video fallback`</i>`{=html}: fall back to
    images, icons or videos from parent sets (if any) when individual
    images/icons/videos for clone sets aren\'t available?
-   `<i>`{=html}Individual fallback settings`</i>`{=html}: click this
    button to open the *individual fallback settings* dialog that lets
    you customize parent fallback settings individually per artwork
    class:

  ----------------------------------------------------------------------------------------------------------------
  ![Individual parent fallback settings](Individual-fallback-settings.png "Individual parent fallback settings")
  ----------------------------------------------------------------------------------------------------------------

-   `<i>`{=html}Default palette`</i>`{=html}: allows the use of a
    customized color-palette when disabled by clicking the
    `<i>`{=html}Edit color palette`</i>`{=html} button that\'s then
    available:

  --------------------------------------------------------
  ![Palette editor](Palette-editor.png "Palette editor")
  --------------------------------------------------------

QMC2 switches back to the default palette of the current style when this
option is enabled.

Note that the use of a style-sheet (see above) and a modified
color-palette are mutually exclusive, that is you can\'t (or shouldn\'t)
use both at the same time.

-   `<i>`{=html}Show status/tool/menu bar`</i>`{=html}: display or hide
    any of the status-, tool- or menu-bars
-   `<i>`{=html}Show progress texts`</i>`{=html}: show small texts in
    the main progress-bar indicating the current activity?
-   `<i>`{=html}Minimize on emulator launch`</i>`{=html}: minimize
    (iconify) all front-end windows when launching an emulator,
    restoring them automatically when the emulator exits
-   `<i>`{=html}Use native file dialogs`</i>`{=html}: Use the system\'s
    own (native) file dialogs when enabled and available, otherwise use
    Qt\'s built-in ones (which is the default and generally recommended)
-   `<i>`{=html}Check single instance`</i>`{=html}: check if another
    instance of QMC2 is already running when starting up?
-   `<i>`{=html}Machine status indicator`</i>`{=html} (`<i>`{=html}only
    when required`</i>`{=html}): show a colored indicator of the
    currently selected machine\'s ROM status (do this always or only
    when `<i>`{=html}required`</i>`{=html})?
-   `<i>`{=html}Show machine name`</i>`{=html} (`<i>`{=html}only when
    required`</i>`{=html}): render machine names as overlay texts into
    all images (do this always or only when
    `<i>`{=html}required`</i>`{=html})?
-   `<i>`{=html}Suppress Qt messages`</i>`{=html}: suppress all messages
    generated by Qt itself (not recommended since they
    `<i>`{=html}may`</i>`{=html} indicate erratic behavior)?
-   `<i>`{=html}Show splash screen`</i>`{=html}: show the splash screen
    when starting up?
-   `<i>`{=html}Show loading animation`</i>`{=html}: show an animation
    whenever the machine list is reloaded, filtered or tagged/untagged?
-   `<i>`{=html}One emulator at a time`</i>`{=html}: terminate all
    running emulator instances when launching a new one
-   `<i>`{=html}Kill emulators on exit`</i>`{=html}: kill emulators when
    exiting QMC2 or leave them up and running?
-   `<i>`{=html}Set working directory from executable`</i>`{=html}: when
    this option is set, QMC2 will change its run-time working directory
    to the path where the running executable is stored \-- this may be
    useful if you want to use `<i>`{=html}relative paths`</i>`{=html}
    elsewhere in the configuration (i. e. for
    `<i>`{=html}portable`</i>`{=html} setups).

#### Files and directories {#files_and_directories}

  --------------------------------------------------------------------------------------------------------------------------------------------------
  ![File and directory settings (front-end related)](Options-frontend-files-and-directories.png "File and directory settings (front-end related)")
  --------------------------------------------------------------------------------------------------------------------------------------------------

Options, meaning and usage:

-   `<i>`{=html}Front end log file`</i>`{=html}: path to the [front-end
    log](#Front-end_log "wikilink") file
-   `<i>`{=html}Favorites file`</i>`{=html}: path to the file used to
    store your [favorite
    machines](#Favorites_and_play-history "wikilink")
-   `<i>`{=html}Play history file`</i>`{=html}: path to the file used to
    store your personal [play
    history](#Favorites_and_play-history "wikilink")
-   `<i>`{=html}Data directory`</i>`{=html}: path where QMC2\'s (static)
    data files are installed (usually predefined by the install
    mechanism)
-   `<i>`{=html}DAT-info database file`</i>`{=html}: SQLite 3 database
    file used as the combined data-store for all DAT-info sources:
    -   `<i>`{=html}Machine info`</i>`{=html}: file used as input for
        the [machine information
        database](#Machine_information "wikilink") (automatically
        re-imported to the DAT-info DB every time the file changes) \--
        there are two separate options for MAME (history.dat) and MESS
        (sysinfo.dat) in order to allow for
        `<i>`{=html}merging`</i>`{=html} them
    -   `<i>`{=html}Emu info`</i>`{=html}: file used as input for the
        [emulator information
        database](#Emulator_information "wikilink") (automatically
        re-imported to the DAT-info DB every time the file changes) \--
        there are two separate options for MAME (mameinfo.dat) and MESS
        (messinfo.dat) in order to allow for
        `<i>`{=html}merging`</i>`{=html} them
    -   `<i>`{=html}Software info`</i>`{=html}: file used as input for
        the [software information
        database](#Software_information "wikilink") (automatically
        re-imported to the DAT-info DB every time the file changes)

`<span id="using_catver_ini">`{=html}`</span>`{=html}

-   `<i>`{=html}Use catver.ini`</i>`{=html}: when this option is enabled
    and the path to [catver.ini](http://www.progettoemma.net/?catlist)
    has been specified, QMC2 will activate two additional machine list
    views ([`<i>`{=html}by
    category`</i>`{=html}](#Category_view "wikilink") and
    [`<i>`{=html}by version`</i>`{=html}](#Version_view "wikilink"));
    any modification of this setting will trigger an automatic reload of
    the machine list - clicking the speed-indicator button will open the
    *catver.ini optimizer* which can be used to potentially speed up
    loading slightly:

  ---------------------------------------------------------------------------------------------------------------
  ![Catver.ini optimizer in action](Options-frontend-catver-ini-optimizer.png "Catver.ini optimizer in action")
  ---------------------------------------------------------------------------------------------------------------

-   `<i>`{=html}Use category.ini`</i>`{=html}: when this option is
    enabled and the path to
    [category.ini](http://sourceforge.net/p/qmc2/code/HEAD/tree/trunk/data/cat/category.ini?format=raw)
    has been specified, QMC2 will activate an additional view
    ([`<i>`{=html}by category`</i>`{=html}](#Category_view "wikilink")),
    merged with the category-data from
    `<i>`{=html}catver.ini`</i>`{=html} when both info-sources are
    specified; any modification of this setting will trigger an
    automatic reload of the machine list
-   `<i>`{=html}Preview/flyer/icon/etc. file/directory`</i>`{=html}:
    click on the radio buttons to switch between file-based
    (ZIP-/7z-archive) or directory-based loading of any machine images,
    and select the file or directory to be used
    -   Note that you can also specify `<i>`{=html}multiple`</i>`{=html}
        folders (or ZIP/7z archives) per image category \-- use
        semicolon (;) to separate them!
    -   For best performance, we recommend to use directory-based
        storage for all image-types except icons, which should be stored
        file-based (ZIP-/7z-archive) \-- please read [this
        FAQ](QMC2_FAQ#What_do_I_have_to_do_to_make_QMC2_access_my_image_.26_icon_collections.3F "wikilink")
        for more details.
    -   If your build includes support for
        [libarchive](http://www.libarchive.org/) you\'ll see **three**
        alternative methods to read archives: *ZIP* (built-in), *7z*
        (built-in) and *Archive* (external). Support for libarchive is
        optional.
    -   Since v0.70, icons will be imported to the so called *icon cache
        database* (once or on demand) in order to speed up loading them.
        There\'s a simple setup dialog for the icon cache database which
        you can reach by clicking the tool-button right of its label
        (disabling the database will fall back to pre-0.70 behavior):

  -------------------------------------------------------------------------------------------------
  ![Icon cache database setup](Options-frontend-icon-cache-setup.png "Icon cache database setup")
  -------------------------------------------------------------------------------------------------

`<span id="defining_additional_artwork_classes">`{=html}`</span>`{=html}

-   *Set up additional artwork classes*: clicking this button will open
    the *additional artwork classes* dialog that enables you to define
    your own custom artwork (image) classes to be used throughout QMC2.
    Just as with *built-in* artwork classes you have the choice between
    folder- or archive-based storage of images (per class), selected in
    the *type* column. The *artwork name* **must be unique** within all
    custom artwork classes. If it contains an ampersand (`&`) as in the
    examples below, the character after it will automatically be used
    for the accelerator key-sequence (`Alt+``<Character>`{=html}), but
    this is optional. Also optional is the selection of an image file
    used as the icon for this artwork class. The *target* defines if
    it\'s used with systems (machines) or software:

  -------------------------------------------------------------------------------------------------------------------------------
  ![Defining additional artwork classes](Options-frontend-additional-artwork-classes.png "Defining additional artwork classes")
  -------------------------------------------------------------------------------------------------------------------------------

Note that you need to activate (or deactivate) custom artwork classes -
just like any other machine- or software-detail - via the [component
setup](#General_layout "wikilink")! You\'ll find artwork for systems as
part of component **(2)** and artwork for software as part of component
**(4)**. When you remove an actively used artwork class it will also be
removed from the respective component.

Note also that using ampersands can help making artwork names unique
when they are used for similar types of assets - for example, using
\"&High score\" for systems and \"High score\" for software would work
fine.

`<span id="selecting_active_image_formats">`{=html}`</span>`{=html}

-   `<i>`{=html}Select image formats`</i>`{=html}: click this button to
    open the `<i>`{=html}image format setup`</i>`{=html} dialog which
    will allow you to activate/deactivate support for any of the
    available image file formats and to change their priorities. The
    up-most activated format is the one which is used first when a
    corresponding image file exists and can be loaded successfully,
    otherwise the next activated format will be used, if available. This
    may continue until the last active format has been reached, so it
    can hurt performance if you overdo or do it wrongly. Only activate
    the formats that you `<b>`{=html}really`</b>`{=html} need and
    prioritize them wisely (for instance, if you have just a few JPG
    images and many PNGs for a certain artwork class, it\'s obviously
    better to prefer PNGs over JPGs). Use `<i>`{=html}drag &
    drop`</i>`{=html} to move the format items (list-internally) in
    order to change their priorities. Note that when all image formats
    are deactivated, PNG will be the default format that\'s reactivated
    automatically. All these settings are
    `<b>`{=html}individual`</b>`{=html} per artwork class (select it
    through the combo-box in the bottom-right corner of the dialog):

  -------------------------------------------------------------------------------------
  ![Image format setup](Options-frontend-image-format-setup.png "Image format setup")
  -------------------------------------------------------------------------------------

-   `<i>`{=html}System notes folder`</i>`{=html}: the base-folder used
    for personal rich-text (HTML) notes about each system (contains the
    actual HTML files named as the systems they represent \-- all of
    this will only be created when it\'s absolutely required, though)
-   `<i>`{=html}System notes template`</i>`{=html}: if you want your
    system-notes to all look quite similar (i.e. common header
    information, common sections) and don\'t want to edit this
    information over and over again, you can just enable this feature
    and point QMC2 to the actual template file; QMC2 comes with a sample
    template which you can use right away and/or edit to your needs (the
    available `<i>`{=html}placeholder macros`</i>`{=html} are explained
    in the [system-notes
    templates](#System-notes_template_macros "wikilink") section) \--
    note that when a template is used, individual HTML system-notes will
    only be stored when the actual data differs from what the template
    creates; if templates are not used, notes will be stored when they
    differ from a `<i>`{=html}null-page`</i>`{=html}
-   `<i>`{=html}Software notes folder`</i>`{=html}: the base-folder used
    for personal rich-text (HTML) notes about each software listed in
    software-lists (sub-directories named as the software-lists will be
    created on-demand, containing the actual HTML files named as the
    software-list entries they represent \-- all of this will only be
    created when it\'s absolutely required, though)
-   `<i>`{=html}Software notes template`</i>`{=html}: if you want your
    software-notes to all look quite similar (i.e. common header
    information, common sections) and don\'t want to edit this
    information over and over again, you can just enable this feature
    and point QMC2 to the actual template file; QMC2 comes with a sample
    template which you can use right away and/or edit to your needs (the
    available `<i>`{=html}placeholder macros`</i>`{=html} are explained
    in the [software-notes
    templates](#Software-notes_template_macros "wikilink") section) \--
    note that when a template is used, individual HTML software-notes
    will only be stored when the actual data differs from what the
    template creates; if templates are not used, notes will be stored
    when they differ from a `<i>`{=html}null-page`</i>`{=html}
-   *Video snap folder*: video snaps (previews) for systems are stored
    in this directory. You can specify multiple folders by separating
    them with semicolon (;).
-   *System/Software manual folder*: these directories are the places
    for storing system- or software-manuals, respectively. Valid paths
    for system manuals must be named as
    `<system-manual-folder>`{=html}`/``<system-name>`{=html}`.pdf`,
    valid paths for software manuals have to be in the form
    `<software-manual-folder>`{=html}`/``<software-list>`{=html}`/``<software-name>`{=html}`.pdf`.
    You can specify multiple folders by separating them with semicolon
    (;). Fallback to a parent\'s PDF manual is done automatically if
    there\'s no document for a clone-machine or -software.
    -   **Note that after applying the settings (saving the manual
        folder(s)) you also have to *scan* for system- and/or
        software-manuals explicitly - click one of the tool-buttons left
        of the folder-inputs to open the scanner:**

  ---------------------------------------------------------------------------------
  ![PDF manual scanner](Options-frontend-manual-scanner.png "PDF manual scanner")
  ---------------------------------------------------------------------------------

#### Machine- / Software-lists {#machine__software_lists}

  -------------------------------------------------------------------------------------
  ![Machine list settings](Options-frontend-machine-list.png "Machine list settings")
  -------------------------------------------------------------------------------------

Options, meaning and usage:

-   *Common settings*
    -   `<i>`{=html}Double-click activation`</i>`{=html}: should a
        `<i>`{=html}double-click`</i>`{=html} with the pointer (usually
        mouse) launch an entry?
    -   `<i>`{=html}Play on sub-list activation`</i>`{=html}: when a
        machine item is activated on a `<i>`{=html}sub-list`</i>`{=html}
        (search-, favorites- or played-lists), should QMC2 play (launch)
        it or jump to the machine list? (the latter is the default
        behavior when this is disabled)
    -   `<i>`{=html}Cursor position`</i>`{=html}: this option specifies
        where the `<i>`{=html}cursor`</i>`{=html} will be positioned in
        any list when QMC2 has to scroll it to make the
        `<i>`{=html}current item`</i>`{=html} visible
    -   `<i>`{=html}Default launch mode`</i>`{=html}: on systems where
        emulator embedding is supported (X11 and Windows right now),
        select the default launch mode
        (`<i>`{=html}embedded`</i>`{=html} or
        `<i>`{=html}independent`</i>`{=html}) used when starting an
        emulator by `<i>`{=html}activating`</i>`{=html} an item from any
        list, i. e. by double-clicking an entry; the default launch mode
        will also be used when starting [foreign emulators with custom
        IDs](#Additional_.28foreign.29_emulators "wikilink") through the
        menu
    -   `<i>`{=html}Update delay`</i>`{=html}: number of milliseconds to
        delay detail updates after selecting an entry; you
        `<i>`{=html}can`</i>`{=html} disable this by choosing 0 (=
        `<i>`{=html}immediatly`</i>`{=html}), but it\'s not recommended,
        especially not on older hardware

```{=html}
<!-- -->
```
-   *Machine lists*
    -   `<i>`{=html}Show BIOS sets`</i>`{=html}: include BIOS sets in
        machine lists? (if not, they will be hidden and can still be
        searched)
    -   `<i>`{=html}Show device sets`</i>`{=html}: include pure device
        sets in machine lists? (if not, they will be hidden and can
        still be searched)
    -   `<i>`{=html}Show ROM status icons`</i>`{=html}: display or hide
        icons indicating the ROM status of a machine (or BIOS set or
        device); toggling this option will trigger an automatic reload
        of the machine list in order to take effect
    -   `<i>`{=html}Auto-trigger ROM check`</i>`{=html}: should a
        full-audit ROM check be triggered automatically when QMC2 finds
        out that the version of the emulator has changed or the number
        of supported sets is different than the number of cached ROM
        states?
    -   `<i>`{=html}ROM state filter`</i>`{=html}: toggle ROM state
        filtering and/or select ROM states to be shown or hidden by the
        filter-mechanism
    -   `<i>`{=html}Sort criteria/order`</i>`{=html}: select the
        criteria and order used when sorting all machine list views
    -   `<i>`{=html}Responsiveness`</i>`{=html}: number of consecutive
        list insertions before doing any GUI updates when loading the
        machine list (this had major impact on performance in earlier
        days, but is more or less irrelevant nowadays, so we recommend
        to just keep the default!)
    -   `<i>`{=html}Save/restore machine selection`</i>`{=html}: save
        and/or restore the last selected machine (on every reload)

```{=html}
<!-- -->
```
-   *Software lists*
    -   `<i>`{=html}No SW snaps for visible details`</i>`{=html}:
        automatically hide software-snaps when the software-detail
        widget is active? (it may be annoying and useless to have both
        activated at the same time since the SW-detail already includes
        a full-featured snapshot viewer)
    -   `<i>`{=html}Software snaps on mouse hover`</i>`{=html}: should
        `<i>`{=html}hovering`</i>`{=html} the mouse cursor over a
        software-list activate the display of any available
        software-snapshots? (otherwise software-snapshots will only be
        displayed when a software-list entry has been
        `<b>`{=html}selected`</b>`{=html})
    -   `<i>`{=html}SW snap position`</i>`{=html}: select where
        software-snapshots (in software-lists) are to be displayed,
        relative to the corresponding entry
    -   `<i>`{=html}Save/restore software selection`</i>`{=html}: save
        and/or restore the last selected software (per system)

#### Shortcut keys {#shortcut_keys}

  ----------------------------------------------------------------------------------------------------------
  ![Defining/scanning shortcut-keys](Options-frontend-shortcut-keys.png "Defining/scanning shortcut-keys")
  ----------------------------------------------------------------------------------------------------------

Usage description:

-   `<i>`{=html}Redefine key sequence`</i>`{=html}: click this button
    for a selected function or key (or double-click on an entry) to
    redefine the key-sequence used to simulate that action or
    special-key
-   `<i>`{=html}Reset`</i>`{=html}: reset a customized key-sequence to
    its default
-   `<b>`{=html}Note the color-indication (red/green) and check for any
    conflicts!`</b>`{=html} (conflicts will also be logged to the
    [front-end log](#Front-end_log "wikilink"))

#### Joystick setup {#joystick_setup}

  -----------------------------------------------------------------------------------
  ![Joystick control setup](Options-frontend-joystick.png "Joystick control setup")
  -----------------------------------------------------------------------------------

Options, meaning and usage:

-   `<i>`{=html}Enable joystick control`</i>`{=html}: this will enable
    (or disable) GUI control via a digital joystick in addition to the
    usual keyboard- and mouse-control
-   `<i>`{=html}Rescan joysticks`</i>`{=html}: rescan the available
    joysticks plugged in / pulled out at run-time
-   `<i>`{=html}Select joystick`</i>`{=html}: choose the joystick device
    used for GUI control (when there\'s only one joystick, it will be
    auto-selected)
-   `<i>`{=html}Auto repeat after`</i>`{=html}: every joystick function
    `<i>`{=html}can`</i>`{=html} be repeated automatically, just like
    any pressed and hold key, and you can control after how many
    milliseconds QMC2 should start auto-repetition
-   `<i>`{=html}Event timeout`</i>`{=html}: this parameter can be used
    to change the polling interval used to check for joystick events
-   `<i>`{=html}Calibrate`</i>`{=html}: calibration means to move all
    axes to their positive and negative maximums so QMC2 knows their
    `<i>`{=html}ranges`</i>`{=html}
-   `<i>`{=html}Test`</i>`{=html}: test the functionality of the
    selected joystick\'s axes, buttons, hats and/or trackballs
-   `<i>`{=html}Map`</i>`{=html}: map joystick functions (axes movement,
    button presses, \...) to GUI control keys, special keys and/or
    directly connected `<i>`{=html}actions`</i>`{=html}
-   `<i>`{=html}Remap`</i>`{=html}: opens a joystick function scanner
    dialog to redefine the currently selected entry
-   `<i>`{=html}Remove`</i>`{=html}: removes and disables the selected
    mapping (if one was made previously)

#### Network and tools {#network_and_tools}

  --------------------------------------------------------------------------------------------------
  ![Network and tool settings](Options-frontend-network-and-tools.png "Network and tool settings")
  --------------------------------------------------------------------------------------------------

Options, meaning and usage:

-   `<i>`{=html}Use HTTP proxy`</i>`{=html}: enable this if you need (or
    want) to use an HTTP proxy for any of QMC2\'s built-in web-browsers
    -   `<i>`{=html}Host / IP`</i>`{=html}: the proxy\'s host name or IP
        address
    -   `<i>`{=html}Port`</i>`{=html}: the port used to contact the
        proxy server
    -   `<i>`{=html}User ID`</i>`{=html}: if proxy-authentication is
        required, enter your user ID here (if not, leave empty)
    -   `<i>`{=html}Password`</i>`{=html}: if proxy-authentication is
        required, enter your password here (if not, leave empty) \--
        note that the password is stored locally, not in clear text, but
        the encryption that\'s used is considered
        `<i>`{=html}weak`</i>`{=html}
-   `<i>`{=html}Browser settings`</i>`{=html}
    -   `<i>`{=html}Restore cookies`</i>`{=html}: when this option is
        activated, QMC2 will store cookies in an SQLite database on exit
        and load them during start-up
    -   `<i>`{=html}Manage store cookies`</i>`{=html}: clicking this
        button will open a simple table-view that you can use to show
        and/or remove individual cookies that are currently stored in
        the DB \-- note that cookies will only be stored when QMC2
        exits, otherwise they are held & managed in memory, so
        `<i>`{=html}new`</i>`{=html} cookies created during the current
        session will not show up here
    -   `<i>`{=html}Clear database`</i>`{=html}: click this button to
        clear the cookie DB (by recreating it)
    -   `<i>`{=html}Cookie database`</i>`{=html}: the SQLite database
        file used for the cookie DB
-   `<i>`{=html}Zip tool`</i>`{=html}
    -   `<i>`{=html}Command`</i>`{=html}: the external command (or path
        to its executable) used to remove a set of
        (`<i>`{=html}obsolete`</i>`{=html} or
        `<i>`{=html}bad`</i>`{=html}) files from ZIP-archived image- or
        icon-collections (never automatically, only when requested by
        the user) \-- note that the command must be capable of removing
        `<b>`{=html}multiple`</b>`{=html} files from a ZIP-archive at
        once
    -   `<i>`{=html}Arguments`</i>`{=html}: argument list passed to the
        zip tool to remove files from an archive \-- valid placeholder
        macros are `<i>`{=html}\$ARCHIVE\$`</i>`{=html} and
        `<i>`{=html}\$FILELIST\$`</i>`{=html}, replaced at run-time with
        the currently processed ZIP archive\'s absolute file path
        (\$ARCHIVE\$) and the space-separated list of files to be
        removed (\$FILELIST\$)
-   `<i>`{=html}7-zip tool`</i>`{=html}
    -   `<i>`{=html}Command`</i>`{=html}: the external command (or path
        to its executable) used to remove a set of
        (`<i>`{=html}obsolete`</i>`{=html} or
        `<i>`{=html}bad`</i>`{=html}) files from 7z-archived image- or
        icon-collections (never automatically, only when requested by
        the user) \-- note that the command must be capable of removing
        `<b>`{=html}multiple`</b>`{=html} files from a 7z-archive at
        once
    -   `<i>`{=html}Arguments`</i>`{=html}: argument list passed to the
        7-zip tool to remove files from an archive \-- valid placeholder
        macros are `<i>`{=html}\$ARCHIVE\$`</i>`{=html} and
        `<i>`{=html}\$FILELIST\$`</i>`{=html}, replaced at run-time with
        the currently processed 7z archive\'s absolute file path
        (\$ARCHIVE\$) and the space-separated list of files to be
        removed (\$FILELIST\$)
-   `<i>`{=html}ROM tool`</i>`{=html}
    -   `<i>`{=html}Command`</i>`{=html}: the command (or path to its
        executable) used as a `<i>`{=html}generic`</i>`{=html} tool for
        any external processing based on the machine\'s ID and/or its
        description \-- it\'s completely up to you what this tool might
        do, ideally though, it should have some sort of ROM management
        functionality :)
    -   `<i>`{=html}Working directory`</i>`{=html}: the working
        directory used for the execution environment of the external ROM
        tool (if empty, QMC2\'s current working directory is used)
    -   `<i>`{=html}Arguments`</i>`{=html}: argument list passed to the
        ROM-tool \-- valid placeholder macros are
        `<i>`{=html}\$ID\$`</i>`{=html} and
        `<i>`{=html}\$DESCRIPTION\$`</i>`{=html}, replaced at run-time
        with the ID of the currently processed machine (\$ID\$) and/or
        its description (\$DESCRIPTION\$)
-   `<i>`{=html}Copy tool output to front end log`</i>`{=html}: when
    this option is enabled, all output generated from running an
    external tool will be copied to the front-end log (i.e. to keep it
    for debugging)
-   `<i>`{=html}Close dialog automatically`</i>`{=html}: when an
    external tool is run, a modal `<i>`{=html}tool-executor
    dialog`</i>`{=html} will pop up, and this option decides if the
    dialog should be kept open until you dismiss it or be closed
    automatically when the command has finished

For details regarding external tools and the expected tool argument
syntax please see section 7 in the
[README](http://sourceforge.net/p/qmc2/code/HEAD/tree/trunk/data/doc/html/us/readme.html?format=raw).

### Emulator setup {#emulator_setup}

All important configuration aspects for QMC2\'s
`<i>`{=html}default`</i>`{=html} emulator as well as (optional)
`<i>`{=html}foreign`</i>`{=html} ones can be set up through the
`<i>`{=html}Emulator`</i>`{=html} tab on the main configuration dialog
(choose `<i>`{=html}Tools`</i>`{=html} -\>
`<i>`{=html}Options`</i>`{=html} from the menu, then select the
`<i>`{=html}Emulator`</i>`{=html} tab).

The default emulator is the one that\'s the main source for all sorts of
information displayed and handled by QMC2, and it must therefore be in
the set of `<i>`{=html}`<b>`{=html}supported`</b>`{=html}`</i>`{=html}
emulators. The configuration of these emulators can be fully controlled
by QMC2 since it `<i>`{=html}knows`</i>`{=html} all of their command
line switches / ini-settings, and it also knows about their
peculiarities and ways to circumvent them in order to handle them
correctly.

Foreign emulators, in contrary, are completely
`<i>`{=html}unknown`</i>`{=html} to QMC2 and thus require the user to
`<i>`{=html}register`</i>`{=html} them before they can be used. However,
the support for foreign emulators (a.k.a.
`<i>`{=html}additional`</i>`{=html} emulators) should be generic and
flexible enough to make most, if not all, of them work through QMC2.

Note that the machine IDs used throughout the front-end are all based on
the default emulator. So if a foreign emulator doesn\'t use the same
IDs, you\'ll also have to supply QMC2 with those if you want to launch
its machines.

#### Global configuration {#global_configuration}

  -------------------------------------------------------------------------------------------------------------
  ![Global emulator configuration](Options-emulator-global-configuration.png "Global emulator configuration")
  -------------------------------------------------------------------------------------------------------------

Usage description:

-   All `<i>`{=html}global`</i>`{=html} settings of the current default
    emulator that QMC2 knows about (through the active configuration
    template) can be customized on this page.
-   As long as no changes were made by the user, QMC2 chooses exactly
    the same default configuration settings that the respective emulator
    would use (without a front-end) when it hasn\'t been explicitly
    configured. That is, QMC2 passes only those settings to the emulator
    which have different `<i>`{=html}values`</i>`{=html} than their
    default values (again, as read from the active configuration
    template).
    -   Note that you can overwrite this standard behavior for certain
        options by activating their *enforce default* toggle-switch (see
        *Actions* column).
-   The interface of the global emulator set up works in the exact same
    way as the [machine-specific
    configuration](#Emulator_configuration "wikilink"), so please refer
    to this section for more details. The main difference between the
    two is that global settings can be seen as a customized default
    configuration, whereas local settings can be used to overwrite them
    for individual machines.
-   It\'s strongly recommended that you read [this
    FAQ](QMC2_FAQ#I.27m_having_trouble_to_set_up_the_emulator_configuration._Am_I_missing_something.3F "wikilink")
    for a better understanding of how QMC2 configures emulators. It also
    explains the different `<i>`{=html}configuration
    scenarios`</i>`{=html} you could flexibly choose from in case you
    want to set up things your own way.
-   Note that there\'s a function to check for obvious differences
    between the active configuration template and the currently selected
    default emulator. In case you\'re missing something, please run it
    and send us the resulting log output (see
    `<i>`{=html}Tools`</i>`{=html} -\> `<i>`{=html}Clean up`</i>`{=html}
    -\> `<i>`{=html}Check template map`</i>`{=html}):

`13:06:53.294: checking template configuration map against selected emulator`\
`13:06:53.371: done (checking template configuration map against selected emulator)`\
`13:06:53.372: check results: 0 differences`

#### Files and directories {#files_and_directories_1}

  ------------------------------------------------------------------------------------------------------------------------------------------------
  ![File and directory settings (emulator related)](Options-emulator-files-and-directories.png "File and directory settings (emulator related)")
  ------------------------------------------------------------------------------------------------------------------------------------------------

Options, meaning and usage:

-   `<i>`{=html}Executable file`</i>`{=html}: this is the path to the
    `<i>`{=html}default`</i>`{=html} emulator\'s executable file (or
    binary) \-- changing this option on-the-fly will trigger a reload of
    the entire machine-list (as soon as you
    `<i>`{=html}apply`</i>`{=html} your changes)
-   `<i>`{=html}Working directory`</i>`{=html}: the working directory
    that\'s used whenever the emulator is launched in
    `<i>`{=html}play`</i>`{=html} or `<i>`{=html}demo`</i>`{=html} mode;
    if unset (= empty), QMC2\'s current working directory will be used
    (whatever that might be)
-   `<i>`{=html}Emulator log file`</i>`{=html}: the file that\'s used to
    store every output produced by the emulator when launched in
    `<i>`{=html}play`</i>`{=html} or `<i>`{=html}demo`</i>`{=html} mode
    \-- this file will be truncated (cleared) whenever QNC2 is restarted
    `<b>`{=html}and`</b>`{=html} the emulator is launched at least once
-   `<i>`{=html}Options template file`</i>`{=html}: the path to the XML
    file representing the `<i>`{=html}emulator configuration
    template`</i>`{=html} used as the rule-base for the configuration of
    the emulator (which should thus be 100% correct / up-to-date) \--
    when you\'ve changed it, for instance to select a customized
    template, either restart QMC2 or select
    `<i>`{=html}Tools`</i>`{=html} -\> `<i>`{=html}Clean up`</i>`{=html}
    -\> `<i>`{=html}Recreate template map`</i>`{=html} from the menu in
    order to refresh this information
-   `<i>`{=html}XML cache database`</i>`{=html}: this SQLite 3 database
    is used to `<i>`{=html}cache`</i>`{=html} the emulator\'s full XML
    data (output from `<i>`{=html}-listxml`</i>`{=html}) in order to
    quickly retrieve that information later / on demand
-   `<i>`{=html}User data database`</i>`{=html}: machine related
    additional information like personal `<i>`{=html}ranks`</i>`{=html}
    (supported by QMC2\'s ranking system) and
    `<i>`{=html}comments`</i>`{=html} (for future use) are stored in /
    retrieved from this SQLite 3 database
    -   The button right of the file name edit can be used to
        `<i>`{=html}clear`</i>`{=html} / initialize the database (all
        data will be removed!) \-- you\'d have to confirm this on a
        follow up safety question, though.
    -   The `<i>`{=html}broom`</i>`{=html} button right of the clear
        button will remove obsolete entries (entries for machine/device
        names that no longer exist) and ones where no data is available
        (no rank / no comment).
-   `<i>`{=html}Machine list cache`</i>`{=html}: all information that\'s
    available in QMC2\'s machine lists is
    `<i>`{=html}cached`</i>`{=html} in this file to speed up the load
    process (this does `<b>`{=html}not`</b>`{=html} include the detailed
    machine information, which will be retrieved on demand)
-   `<i>`{=html}ROM state cache`</i>`{=html}: ROM status / audit
    information gathered while checking ROMs will be stored in this
    cache file so you don\'t need to recheck ROMs every time \-- note
    that you have to check the ROMs of at least one machine to create
    this file, or select `<i>`{=html}Tools`</i>`{=html} -\>
    `<i>`{=html}Check ROMs`</i>`{=html} from the menu to trigger a
    `<i>`{=html}full audit`</i>`{=html}
-   `<i>`{=html}Software list cache DB`</i>`{=html}: software-list data
    that\'s collected through the `<i>`{=html}-listsoftware`</i>`{=html}
    command will be `<i>`{=html}cached`</i>`{=html} in this SQLite 3
    database to speed up loading of software-lists
-   `<i>`{=html}Software state cache`</i>`{=html}: when software-state
    checking is enabled, individual state cache files (`*.ssc`) for each
    software-list will be stored in the directory specified here
-   `<i>`{=html}General software folder`</i>`{=html}: whenever software
    is to be loaded outside of software-lists (i.e. through the
    [file-chooser](#File_chooser "wikilink")), this directory will be
    used as the starting point to search for software; if this directory
    contains a folder that\'s named like the current machine\'s ID (or
    short-name), QMC2 will automatically choose this sub-folder instead
    \-- note that you can `<b>`{=html}explicitly`</b>`{=html} specify a
    software-folder for each machine (in the respective dialogs), in
    which case the `<i>`{=html}general software folder`</i>`{=html}
    setting will be ignored
-   `<i>`{=html}Automatically recreate all emulator caches when the
    output from \'-listfull\' changes`</i>`{=html}: it does what it
    says :), and we recommend that you keep it enabled (note that
    changes to devices and software-lists aren\'t recognized
    automatically, though)
-   `<i>`{=html}Skip emulator identification when the file\'s
    modification time hasn\'t changed`</i>`{=html}: this should be
    pretty self-explanatory :). As long as you don\'t fiddle with the
    modification times of the emulator executable file(s) on disk this
    should speed up loading nicely (and is therefore enabled by default)

#### Additional (foreign) emulators {#additional_foreign_emulators}

  -------------------------------------------------------------------------------------------------------------------------------------
  ![Setting up additional (foreign) emulators](Options-emulator-additional-emulators.png "Setting up additional (foreign) emulators")
  -------------------------------------------------------------------------------------------------------------------------------------

Usage description:

-   To register a new foreign emulator, enter its
    `<b>`{=html}unique`</b>`{=html} name (which identifies the emulator
    throughout QMC2) into `<i>`{=html}Emulator name`</i>`{=html},
    specify the `<b>`{=html}required`</b>`{=html} path to its
    `<i>`{=html}Executable file`</i>`{=html}, the optional
    `<i>`{=html}Working directory`</i>`{=html} and the command line
    `<i>`{=html}Arguments`</i>`{=html} used when launching it. Then
    click on the `<i>`{=html}Add`</i>`{=html} button to add the emulator
    to the list in the upper area.
    -   You can optionally change the icon used for a registered
        emulator by clicking the left-most tool-button (showing the
        current icon). Press and hold the button to open its attached
        menu which contains an action to reset the icon to the default
        `<i>`{=html}alien`</i>`{=html} icon (or no icon at all).
-   Note that the previous step alone doesn\'t activate (nor save) the
    newly registered emulator(s) \-- you have to click
    `<i>`{=html}Apply`</i>`{=html} (or `<i>`{=html}Ok`</i>`{=html}) for
    changes to take effect!
-   When you click on an entry in the list of registered emulators, the
    input fields below the list will be filled with its data which you
    can edit/replace whenever needed (again,
    `<i>`{=html}apply`</i>`{=html} your changes to take effect).
-   Foreign emulators that use different machine IDs than what the
    default emulator (MAME) uses will require you to specify their
    `<i>`{=html}foreign IDs`</i>`{=html} as well. To do so, click on the
    \"Custom IDs\...\" tool-button (right-most column) and edit the IDs
    & descriptions in the dialog that\'s popping up (as shown in the
    screen shot above).
    -   As with the foreign emulators they belong to, you can optionally
        specify individual icons per custom ID by clicking the left-most
        tool-button (showing the current icon). Press and hold the
        button to open its attached menu which contains an action to
        reset the icon to the default `<i>`{=html}Pac-Man`</i>`{=html}
        icon (or no icon at all).
-   Note the two placeholder macros `<i>`{=html}\$ID\$`</i>`{=html} and
    `<i>`{=html}\$DESCRIPTION\$`</i>`{=html}: \$ID\$ will be replaced
    with the current (or custom) ID of the machine, \$DESCRIPTION\$ will
    be replaced with the current (or custom) description/title of it.
    This is done for command-line arguments when the emulator is
    launched as well as for entries of the [`<i>`{=html}Foreign
    emulators`</i>`{=html}
    view](#Foreign_emulators_.2F_foreign_IDs "wikilink"). The view is
    dynamically created / updated whenever foreign IDs are modified and
    the settings are `<i>`{=html}applied`</i>`{=html}.
-   The `<i>`{=html}Display format`</i>`{=html} combo-box lets you
    choose the way foreign ID entries are displayed in the
    [`<i>`{=html}Foreign emulators`</i>`{=html}
    view](#Foreign_emulators_.2F_foreign_IDs "wikilink").
-   You can `<i>`{=html}copy`</i>`{=html} foreign IDs from one emulator
    to another which should make your life easier in many cases (see
    `<i>`{=html}Copy IDs`</i>`{=html} menu button).
-   Take care to include the \$ID\$ placeholder at the correct place
    within the command line arguments! At the very least it won\'t work
    correctly if \$ID\$ is omitted, which is why the existence of the
    \$ID\$ placeholder is indicated in green (`<i>`{=html}probably
    OK`</i>`{=html}) or yellow (`<i>`{=html}probably NOT
    OK`</i>`{=html}).
    -   However, note that when you launch a foreign emulator
        `<i>`{=html}directly`</i>`{=html}, that is without passing it a
        `<i>`{=html}foreign ID`</i>`{=html}, both the \$ID\$ and
        \$DESCRIPTION\$ placeholders will be replaced with empty
        strings. So if you intend to launch foreign emulators directly
        as well, choose a command line / custom ID combination that
        would work in both cases. Otherwise just register an additional
        foreign emulator with modified arguments, probably omitting
        \$ID\$ completely (you can ignore the `<i>`{=html}missing
        \$ID\$`</i>`{=html} warning indication in this case, of course).

Notes:

-   `<b>`{=html}Foreign emulators are seen as
    `<i>`{=html}aliens`</i>`{=html} by QMC2`</b>`{=html}, which
    basically means that it has not much control over them, and there
    may be situations we\'ll never be able to support (we\'re not aware
    of any yet, though). Also, `<i>`{=html}embedding`</i>`{=html} of
    foreign emulators will most likely only work if they are
    `<i>`{=html}close enough`</i>`{=html} to current MAME (i.e. derived
    from them or just slightly older versions).

## ROM- and software-states {#rom__and_software_states}

Every single machine (or set/system) has a `<i>`{=html}ROM
state`</i>`{=html} in QMC2 which represents the set\'s verification
status from MAME (determined through the emulator\'s `-verifyroms`
command). Same basically holds for known software contained in
software-lists, this time called
`<i>`{=html}software-states`</i>`{=html} (determined through the
emulator\'s `-verifysoftlist` command).

### Checking ROM-states {#checking_rom_states}

Since the process of checking all ROMs may be a very time-consuming task
(depending greatly on the number of supported sets, the available files
in your ROM path(s) and the overall system performance), QMC2 does not
trigger this automatically unless explicitly told to do so. So don\'t be
surprised that the ROM states of all sets are
`<i>`{=html}unknown`</i>`{=html} in the first place, which is indicated
through the blue sphere icon shown in front of the title of each item.

A `<i>`{=html}full audit`</i>`{=html} to check the complete collection
can be triggered through the `<i>`{=html}Tools`</i>`{=html} menu (select
`<i>`{=html}Check ROMs`</i>`{=html}). When a \-- presumably valid \--
ROM state cache already exists, you\'ll be warned that this process may
take long and all cached ROM state information will be recreated. This
is just a safety measure in case you\'ve unintentionally hit the
`<i>`{=html}check ROMs`</i>`{=html} action (i.e. via its tool-bar icon).

Note that QMC2 also allows for checking ROM states of
`<b>`{=html}individual`</b>`{=html} sets (or a collection of *tagged*
sets). This is especially useful when just a few ROMs were updated and a
full audit is thus not really required.

Whenever ROM states are checked, QMC2 stores this information for later
use in its so called [ROM state cache
file](#Files_and_directories_2 "wikilink"). Every time ROM state
information changes \-- either after an audit or when loaded from cache
\-- a short state info message is written to the front-end log (example
for using a valid ROM state cache):

`12:09:27.411: loading ROM state from cache`\
`12:09:27.450: done (loading ROM state from cache, elapsed time = 00:00.038)`\
`12:09:27.453: 2620 cached ROM states loaded`\
`...`\
`12:09:28.039: 1772 machines, 0 BIOS sets and 848 devices loaded`\
`12:09:28.039: ROM state info: L:2620 C:2091 M:529 I:0 N:0 U:0`

You can also instruct QMC2 to automatically check ROM states whenever it
considers the state-cache to be `<i>`{=html}out-of-date`</i>`{=html}
(see the `<i>`{=html}auto-trigger ROM check`</i>`{=html} option on the
[setup dialog\'s `<i>`{=html}machine list`</i>`{=html}
page](#Machine-_.2F_Software-lists "wikilink")) which will be triggered
when the ROM state cache file can\'t be found or is
`<i>`{=html}invalid`</i>`{=html}, when the number of supported sets
differs the number of cached states or when at least one system\'s ROM
state is `<i>`{=html}unknown`</i>`{=html} (and that information isn\'t
contained in the cache itself). Here\'s a log excerpt for this kind of
setup (MAME example, after clearing the ROM state cache):

`12:05:07.131: 28560 machines, 67 BIOS sets and 34 devices loaded`\
`12:05:07.131: ROM state info: L:28661 C:? M:? I:? N:? U:28661`\
`12:05:07.133: WARNING: ROM state cache is incomplete or not up to date, triggering an automatic ROM check`\
`...`\
`12:05:07.388: verifying ROM status for all sets`\
`12:05:51.731: checking real status of 13 sets not mentioned during full audit`\
`12:05:58.923: done (checking real status of 13 sets not mentioned during full audit)`\
`12:05:58.932: done (verifying ROM status for all sets, elapsed time = 00:51.544)`\
`12:05:58.932: ROM state info: L:28661 C:25748 M:2911 I:2 N:0 U:0`

### Checking software-states {#checking_software_states}

Like with the `<i>`{=html}ROM states`</i>`{=html} for machines, state
information for software-sets isn\'t checked automatically. You have to
enable it explicitly and trigger `<i>`{=html}check
software-states`</i>`{=html} (see [this
section](#Software_lists "wikilink")) for each software-list to get
state information displayed as colored icons. When software-states
haven\'t been checked yet their software\'s states default to
`<i>`{=html}unknown`</i>`{=html}.

State information gathered during software-list audits will be cached as
individual state cache files (`*.ssc`) in the `<i>`{=html}software state
cache`</i>`{=html} folder specified on [this
tab](#Files_and_directories_2 "wikilink") of the main setup dialog.
Every time state-information for a software-list changes \-- either
after an audit or when loaded from cache \-- a short state info message
gets written to the front-end log:

`12:47:00.425: state info for software-list 'neogeo': L:240 C:164 M:0 I:76 N:0 U:0`

### Meaning of ROM- and software-states {#meaning_of_rom__and_software_states}

Machine list statistics are shown in the lower-left corner of the main
widget, below the machine list. Similarly, combined statistics for all
software-lists supported by a system are shown below the software-list
widget. All letters (and their colors) have the meanings as shown in the
table below. These letters are also used for all ROM- or software-state
infos written to the front-end log.

+-------------+-------------+-------------+-------------+-------------+
| State       | State name\ | State       | State icon\ | State       |
| letter\     | \-\-\--     | color\      | \-\-\--     | meaning\    |
| \-\-\--     |             | \-\-\--     |             | \-\-\--     |
+:============+:============+:============+:============+:============+
| `<b>        | `<i>`{=htm  | green       | ![Icon for  | `<i         |
| `{=html}C`< | l}correct`< |             | ROM state   | >`{=html}`< |
| /b>`{=html} | /i>`{=html} |             | \'corre     | b>`{=html}C |
|             |             |             | ct\'](Spher | `</b>`{=htm |
|             |             |             | e_green.png | l}orrect`</ |
|             |             |             |  "Icon for  | i>`{=html}: |
|             |             |             | ROM state ' | All dumps   |
|             |             |             | correct'"){ | exist       |
|             |             |             | width="16"} | emu         |
|             |             |             | / ![Icon    | lator-wise; |
|             |             |             | for SW      | they also   |
|             |             |             | state       | exist in    |
|             |             |             | \'correct\  | your local  |
|             |             |             | '](Software | collection, |
|             |             |             | _correct.pn | and their   |
|             |             |             | g "Icon for | header      |
|             |             |             |  SW state ' | check-sums  |
|             |             |             | correct'"){ | are the     |
|             |             |             | width="18"} | expected    |
|             |             |             |             | ones. The   |
|             |             |             |             | machine or  |
|             |             |             |             | software    |
|             |             |             |             | will most   |
|             |             |             |             | likely work |
|             |             |             |             | fine        |
|             |             |             |             | (provided   |
|             |             |             |             | its driver  |
|             |             |             |             | is mature   |
|             |             |             |             | enough).    |
+-------------+-------------+-------------+-------------+-------------+
| `<b>        | `<i>`{=     | yellow      | ![Icon for  | `<i>`{=htm  |
| `{=html}M`< | html}mostly | green       | ROM state   | l}`<b>`{=ht |
| /b>`{=html} | correct`<   |             | \'mostly    | ml}M`</b>`{ |
|             | /i>`{=html} |             | correct     | =html}ostly |
|             |             |             | \'](Sphere_ | correct`</  |
|             |             |             | yellowgreen | i>`{=html}: |
|             |             |             | .png "Icon  | One or more |
|             |             |             | for ROM sta | dumps are   |
|             |             |             | te 'mostly  | missing or  |
|             |             |             | correct'"){ | bad         |
|             |             |             | width="16"} | (emul       |
|             |             |             | / ![Icon    | ator-wise), |
|             |             |             | for SW      | but your    |
|             |             |             | state       | collection  |
|             |             |             | \'mostly    | has all     |
|             |             |             | correct\']  | (correct)   |
|             |             |             | (Software_m | dumps that  |
|             |             |             | ostlycorrec | are         |
|             |             |             | t.png "Icon | available.  |
|             |             |             |  for SW sta | The machine |
|             |             |             | te 'mostly  | or software |
|             |             |             | correct'"){ | may not     |
|             |             |             | width="18"} | work (as    |
|             |             |             |             | expected),  |
|             |             |             |             | but most of |
|             |             |             |             | the time it |
|             |             |             |             | will run    |
|             |             |             |             | fine        |
|             |             |             |             | (provided   |
|             |             |             |             | its driver  |
|             |             |             |             | is mature   |
|             |             |             |             | enough).    |
+-------------+-------------+-------------+-------------+-------------+
| `<b>        | `           | red         | ![Icon for  | `<i>`       |
| `{=html}I`< | <i>`{=html} |             | ROM state   | {=html}`<b> |
| /b>`{=html} | incorrect`< |             | \'incorre   | `{=html}I`< |
|             | /i>`{=html} |             | ct\'](Spher | /b>`{=html} |
|             |             |             | e_red.png " | ncorrect`</ |
|             |             |             | Icon for RO | i>`{=html}: |
|             |             |             | M state 'in | One or more |
|             |             |             | correct'"){ | dumps in    |
|             |             |             | width="16"} | your        |
|             |             |             | / ![Icon    | collection  |
|             |             |             | for SW      | are bad     |
|             |             |             | state       | (there may  |
|             |             |             | \'inc       | also be     |
|             |             |             | orrect\'](S | missing or  |
|             |             |             | oftware_inc | bad dumps   |
|             |             |             | orrect.png  | emul        |
|             |             |             | "Icon for S | ator-wise). |
|             |             |             | W state 'in | The machine |
|             |             |             | correct'"){ | or software |
|             |             |             | width="18"} | may not     |
|             |             |             |             | work, and   |
|             |             |             |             | most of the |
|             |             |             |             | time it     |
|             |             |             |             | won\'t.     |
+-------------+-------------+-------------+-------------+-------------+
| `<b>        | `<i>        | gray        | ![Icon for  | `<i>`{=     |
| `{=html}N`< | `{=html}not |             | ROM state   | html}`<b>`{ |
| /b>`{=html} | found`<     |             | \'not       | =html}N`</b |
|             | /i>`{=html} |             | foun        | >`{=html}ot |
|             |             |             | d\'](Sphere | found`</    |
|             |             |             | _grey.png " | i>`{=html}: |
|             |             |             | Icon for RO | One or more |
|             |             |             | M state 'no | required    |
|             |             |             | t found'"){ | dumps are   |
|             |             |             | width="16"} | missing in  |
|             |             |             | / ![Icon    | your        |
|             |             |             | for SW      | collection  |
|             |             |             | state \'not | (there may  |
|             |             |             | found\'](   | also be     |
|             |             |             | Software_no | missing or  |
|             |             |             | tfound.png  | bad dumps   |
|             |             |             | "Icon for S | emul        |
|             |             |             | W state 'no | ator-wise). |
|             |             |             | t found'"){ | The machine |
|             |             |             | width="18"} | or software |
|             |             |             |             | will not    |
|             |             |             |             | work.       |
+-------------+-------------+-------------+-------------+-------------+
| `<b>        | `<i>`{=htm  | blue        | ![Icon for  | `<i         |
| `{=html}U`< | l}unknown`< |             | ROM state   | >`{=html}`< |
| /b>`{=html} | /i>`{=html} |             | \'unkn      | b>`{=html}U |
|             |             |             | own\'](Sphe | `</b>`{=htm |
|             |             |             | re_blue.png | l}nknown`</ |
|             |             |             |  "Icon for  | i>`{=html}: |
|             |             |             | ROM state ' | The         |
|             |             |             | unknown'"){ | ROM-/sof    |
|             |             |             | width="16"} | tware-state |
|             |             |             | / ![Icon    | of the      |
|             |             |             | for SW      | respective  |
|             |             |             | state       | machine or  |
|             |             |             | \'unknown\  | software    |
|             |             |             | '](Software | hasn\'t     |
|             |             |             | _unknown.pn | been        |
|             |             |             | g "Icon for | checked yet |
|             |             |             |  SW state ' | (or         |
|             |             |             | unknown'"){ | something   |
|             |             |             | width="18"} | went wrong  |
|             |             |             |             | during the  |
|             |             |             |             | check, or   |
|             |             |             |             | the check   |
|             |             |             |             | was         |
|             |             |             |             | prematurely |
|             |             |             |             | in          |
|             |             |             |             | terrupted). |
+-------------+-------------+-------------+-------------+-------------+

Individual states are displayed in the machine- or software-list itself,
indicated by the icons shown above. In case of `<i>`{=html}BIOS
sets`</i>`{=html} the icons contain a white `<b>`{=html}B`</b>`{=html},
and state-icons for `<i>`{=html}device sets`</i>`{=html} contain a white
`<b>`{=html}D`</b>`{=html}.

Note that with regard to ROM states there are also less obvious
situations. One of them is discussed in [this
FAQ](QMC2_FAQ#How_come_the_ROM_state_of_a_machine_is_correct_.28or_mostly_correct.29_but_the_emulator_still_considers_it_bad_when_I_start_it.3F "wikilink")
(`<i>`{=html}referenced devices`</i>`{=html}). Another one is that some
ROM dumps are marked as `<i>`{=html}optional`</i>`{=html}. This has no
impact on the ROM states, but the
[ROMAlyzer](#Analyzing_sets_with_the_ROMAlyzer "wikilink") can help
identifying those situations.

## Checking your image collection {#checking_your_image_collection}

QMC2 includes a built-in tool \-- the `<i>`{=html}image
checker`</i>`{=html} \-- which supports you in the fight for keeping
your image- and icon-collections clean and up-to-date.

Select the image type to be checked, the number of threads used when
checking images (icon checks are not multi-threaded), and then click the
green `<i>`{=html}Start/Stop`</i>`{=html} button on the right to start
the scan:

  ------------------------------------------------------------------------------
  ![Image checker GUI](Image-checker-gui.png "Image checker GUI"){width="800"}
  ------------------------------------------------------------------------------

You can switch to the log at any time, but scans are usually faster when
you only do this `<i>`{=html}after`</i>`{=html} the scan is complete:

  ------------------------------------------------------------------------------
  ![Image checker log](Image-checker-log.png "Image checker log"){width="800"}
  ------------------------------------------------------------------------------

Note that scans can be interrupted at any time by clicking the (now red)
`<i>`{=html}Start/Stop`</i>`{=html} button again.

When the check-able tool-button right of the thread number is checked
(active), machine items from the master list will be selected whenever
an item in the found- or missing-list is selected.

Right of the `<i>`{=html}Start/Stop`</i>`{=html} button you\'ll find two
buttons to `<i>`{=html}clear all`</i>`{=html} lists and the log (gives
memory back when the dialog is no longer used) and to `<i>`{=html}save
the log\'`</i>`{=html}s current contents to a local file.

When `<i>`{=html}bad`</i>`{=html} (corrupt) image files were found
during the check, they will be contained in the
`<i>`{=html}missing`</i>`{=html} list \-- QMC2 cannot use them, so they
are are also classified as missing internally. However, the image
checker will symbolize bad files explicitly with a warning icon in front
of them, and the bad-counter will be set accordingly in this case (also
check the log for image-reader errors). The bad-count is placed on a
toggle-button above the missing list, and it will trigger a filtering of
the missing-list to only show the bad ones when it\'s activated (or to
show all missing images when it\'s deactivated). Use the
`<i>`{=html}remove bad image files`</i>`{=html} button next to it in
order to remove the corrupt files.

And finally, there\'s a button above the
`<i>`{=html}obsolete`</i>`{=html} list to remove files that couldn\'t be
mapped to any machine and are thus obsolete.

Notes:

-   When image- or icon-files are stored directory-based, the removal of
    any files will be done with Qt built-in functionality. In case of
    `<i>`{=html}zipped`</i>`{=html} or `<i>`{=html}7-zipped`</i>`{=html}
    images / icons the removal is done through the [external zip or
    7-zip tool](#Network_and_tools "wikilink").
-   Testing for bad icons is currently not possible, so the bad-counter
    / bad-file-removal buttons will be hidden when icons are checked.

## Analyzing sets with the ROMAlyzer {#analyzing_sets_with_the_romalyzer}

In contrast to the [**ROM**](#Checking_ROM-states "wikilink") or
[**software**](#Checking_software-states "wikilink") check features,
which basically tell us what the emulator thinks about the state of the
available dumps (this is actually just a *cursory inspection* since it
only checks against header check-sums, and it doesn\'t reveal much
detail on what\'s up with individual dumps or which files it actually
tries to use), QMC2\'s *ROMAlyzer* takes a much deeper look into each
ROM and/or CHD file contained in one or more sets, and reveals that
through its user interface. It\'s designed to be run in *batch mode*
(i.e. for analyzing the complete collection, or parts of it) as well as
for individual checks.

As of version 0.52 the ROMAlyzer has evolved to a full-featured ROM
management tool, and although we\'re not aiming to compete with other
existing tools like [*clrmamepro*](http://mamedev.emulab.it/clrmamepro/)
(cmpro) or [*RomCenter*](http://www.romcenter.com/) it\'s meanwhile
quite feasible to manage your ROM- and software-collections with QMC2\'s
ROMAlyzer. The most important advantage of QMC2\'s ROMAlyzer compared to
the other tools probably is that it\'s **platform-independent**.

There are **two separate instances** of the ROMAlyzer running in
different *modes*, one for *systems* and one for *software* (or
software-lists). The ROMAlyzer\'s software-mode basically acts the same
way as its system-mode pendant, additionally honoring the software-list
a *set* belongs to. Since they are so similar, the following sections
will only describe the ROMAlyzer\'s system-mode. Just keep in mind that
there\'s equivalent functionality for software / software-lists.
However, note that certain features are named differently in
software-mode (and some system-mode specific functions aren\'t available
at all).

### General usage {#general_usage}

To utilize the ROMAlyzer, specify one or more sets to be analyzed as a
list of space-separated *match patterns* and click *Analyze*.
Alternatively, you can use the respective items in the system or
software context-menus to initiate the analysis of the currently
selected set. There\'s also a menu action for analyzing all *tagged*
sets in a row (see *Machine* -\> *Check* -\> *Analyze ROMs (tagged)* in
the main menu).

  ---------------------------------------------------------------------------
  ![ROMAlyzer report](Romalyzer-report.png "ROMAlyzer report"){width="600"}
  ---------------------------------------------------------------------------

Each *match pattern* can be a short name of a set (the set\'s ID) or any
combination of characters and *wildcards* (see [Qt\'s
wildcard-matching](http://doc.qt.io/qt-4.8/qregexp.html#wildcard-matching)
for details) to specify a *filter* for sets to be included. For
instance, if you\'d like to run the ROMAlyzer over the complete
collection just enter `*`, or in case you\'d want to check all sets that
start with a digit you could use `[0-9]*` to accomplish that.

Here are some more or less unsorted facts on what the ROMAlyzer does to
analyze sets, and how it\'s performed (including usage information and
recommendations where applicable):

-   The ROMAlyzer imitates the emulator\'s way of finding ROMs, using
    their [CRCs](http://en.wikipedia.org/wiki/Cyclic_redundancy_check)
    to identify the individual dumps which are stored in ZIP- or
    7z-archives (the CRCs are looked up in the archive\'s
    header/directory structure).
    -   ZIP- and 7z-archived ROMs will be loaded (decompressed) and
        their check-sums will be recalculated on-the-fly which will also
        identify any archive integrity issues (i.e. a header check-sum
        doesn\'t match the *real* check-sum of an archive\'s member).
-   ROMs which are stored as regular files in folders named as the
    corresponding machines will also be loaded to calculate their
    check-sums (only in this case - and for CHDs which are regular files
    per definition - the file names really matter).
-   The ROMAlyzer uses the XML data to compare expected check-sums and
    sizes against the calculated ones. It also gathers all information
    about required/optional ROM & CHD dumps, if they need to / can be
    merged from other sets etc. pp. from the XML data.
-   All required hash algorithms are supported: CRC(-32),
    [SHA-1](http://en.wikipedia.org/wiki/SHA-1) and
    [MD5](http://en.wikipedia.org/wiki/MD5) (note that MD5 check-sums
    are no longer included in the emulator\'s XML data, so you should
    disable their calculation in the [ROMAlyzer
    settings](#ROMAlyzer_settings "wikilink"); it\'s only there for
    backward-compatibility and disabled per default).
-   CHD verification is accomplished through the comparison of the
    header check-sums (stored in the CHD) with the expected hash values
    (from the XML data); you can optionally enable deeper file integrity
    verifications through the *CHD manager* (`chdman`) which is thus
    required to use this feature (can be slow).
    -   The *CHD manager* will allow you to optionally update your CHDs
        on-the-fly if applicable \-- **please backup your CHDs before
        enabling automatic updates!** Also, make absolutely sure you\'re
        using the latest version of `chdman`, that is, the version that
        came with your current MAME release. QMC2 assumes that CHD
        version 5 is the latest and greatest format, and it will only
        try to update a CHD if its version is less than that.
    -   For best performance, choose a temporary working directory for
        the CHD manager which is **on the same file system** as the CHDs
        you\'re analyzing! The reason for this is that in the final step
        we simply rename/move the updated chdman\'s output to replace
        the old CHD. If it\'s on the same file system, the update will
        just change the meta-data (and will not have to move the real
        data).
    -   If QMC2 is unable to replace an updated CHD (for instance due to
        missing write permission on the ROM path) it will keep the
        updated file in the CHD manager\'s temporary working directory
        and you\'ll need to copy/move it manually.
-   ROM and CHD files will **never** be fully loaded into memory while
    analyzing, only small blocks of data are read for hash calculation
    and dropped directly after use. However, the [*set
    rewriter*](#Rewriting_sets "wikilink") will load **all**
    uncompressed data of a set into memory \-- so if you\'re planning to
    use this feature, a system with at least 4 GB of RAM is recommended
    (it actually only depends on the largest ROM set available in MAME,
    not counting any CHDs here).
-   Long ROMAlyzer runs can be paused / resumed or interrupted at nearly
    any time. Except when a set is currently being rewritten,
    interruptions take place immediately, and a running external
    `chdman`-process will be terminated.
    -   Pausing the analysis is *nicer* and takes place asynchronously,
        waiting for the current set to finish its analysis. You can then
        still *stop* the analysis if you like.
-   ROM sets that use merged files will also be checked for their
    *merge-states*. Possible states include:
    -   ![Merge status OK](Merge_ok.png "Merge status OK"){width="16"}
        (OK): All merged files are at their expected places and are
        taken from the parent set.
    -   ![Merge status
        WARNING](Merge_warning.png "Merge status WARNING"){width="16"}
        (WARNING): One or more files to be merged are taken from the
        child set, but if the parent set already has the files (needs it
        anyway), they can be considered obsolete within the child set
        (it\'s OK, but you can free some space by reorganizing your
        sets).
    -   ![Merge status
        CRITICAL](Merge_critical.png "Merge status CRITICAL"){width="16"}
        (CRITICAL): One or more files to be merged are not found or
        otherwise *bad* in both the parent and the child set.

The ROMAlyzer\'s log will contain more useful details about each file it
tried to read (or write):

  ------------------------------------------------------------------
  ![ROMAlyzer log](Romalyzer-log.png "ROMAlyzer log"){width="600"}
  ------------------------------------------------------------------

Here\'s the log output for the analysis of a machine that contains a
CHD:

`14:49:52.584: analysis started`\
`14:49:52.584: determining list of machines to analyze`\
`14:49:52.584: done (determining list of machines to analyze)`\
`14:49:52.584: 1 machine to analyze`\
`14:49:52.584: analyzing 'voyager'`\
`14:49:52.584: parsing XML data for 'voyager'`\
`14:49:52.586: done (parsing XML data for 'voyager')`\
`14:49:52.586: checking 3 files for 'voyager'`\
`14:49:52.618: loading 'stv.u23' with CRC '0bed28b6' from '/home/games/mame/roms/voyager.zip' as 'stv.u23'`\
`14:49:52.704: loading 'trident_tgui9680_bios.bin' with CRC '1eebde64' from '/home/games/mame/roms/voyager.zip' as 'trident_tgui9680_bios.bin'`\
`14:49:52.710: loading '/home/games/mame/roms/voyager/voyager.chd'`\
`14:49:52.711: CHD header information:`\
`14:49:52.712:   tag: MComprHD`\
`14:49:52.712:   version: 5`\
`14:49:52.713:   compressors: lzma (LZMA), zlib (Deflate), huff (Huffman), flac (FLAC)`\
`14:49:52.715:   number of bytes per hunk: 4,096`\
`14:49:52.715:   number of bytes per unit: 512`\
`14:49:52.716:   logical size: 19.41 GB (20,842,859,520 B)`\
`14:49:52.718:   real size: 3.44 GB (3,698,419,901 B)`\
`14:49:52.718:   SHA-1 check-sum: 8b94f2420f6abb40148e4ba6eed8819d8e85dbde`\
`14:49:52.719:   raw SHA-1 check-sum: c6da45873ef656bdd973974ece02eba99412622a`\
`14:49:52.720: using CHD v5 header check-sums for CHD verification`\
`14:49:52.722: done (checking 3 files for 'voyager')`\
`14:49:52.722: done (analyzing 'voyager')`\
`14:49:52.723: 0 sets remaining`\
`14:49:52.726: analysis ended - elapsed time = 00:00:00.142`

**Note:**

-   UI updates to the analyzer- and log-views are *fairly expensive*, so
    the **ROMAlyzer runs remarkably faster when you don\'t watch these
    views** while longer jobs are being processed!

### ROMAlyzer settings {#romalyzer_settings}

Nearly all of ROMAlyzer\'s options are combined on its *Settings* tab.
They define how the ROMAlyzer runs and what steps it will perform.

  ---------------------------------------------------------------------------------
  ![ROMAlyzer settings](Romalyzer-settings.png "ROMAlyzer settings"){width="800"}
  ---------------------------------------------------------------------------------

The settings in detail:

-   *General analysis flags and limits*
    -   *Flags*
        -   *Append*: When checked, the analysis report is appended to
            the existing report. Otherwise the report is cleared
            (recommended).
        -   *Scroll*: Automatically scroll the report so that the last /
            currently processed entry is always visible?
        -   *Select*: When this flag is set, selecting an entry in the
            ROMAlyzer report will cause the corresponding item in the
            machine list to be selected as well.
    -   *Expansion*
        -   *File info*: File (dump) information is automatically
            expanded when this option is set.
        -   *Check-sums*: Calculated check-sums will be auto-expanded
            when this option is on.
    -   *Hashes*
        -   *CRC-32*: Calculates CRC-32 check-sums (and uses them for
            ROM verification).
        -   *SHA-1*: Calculates SHA-1 hashes (and uses them for ROM
            verification).
        -   *MD5*: Calculates MD5 hashes (and uses them for ROM
            verification, if available \-- this should be kept disabled
            because MD5 is anyway no longer part of the XML data unless
            you\'re using a fairly old version of the emulator!).
    -   *Limits*
        -   *File size*: Files larger than this limit (in MB) will not
            be loaded / analyzed. For ZIP-/7z-archives this is the
            uncompressed size of member-files. A value of `0` means *no
            limit* (which is totally safe).
        -   *Log size*: When the number of lines in the ROMAlyzer log
            exceeds this limit, the oldest line will be removed. A value
            of `0` means *no limit* (we recommend to limit the log to a
            few thousand lines).
        -   *Reports*: When the number of items in the *analyzer report*
            exceeds this limit, older items will be removed from it. A
            value of `0` means *no limit* (we recommend to limit the
            report to a few thousand items).
    -   *Backup settings*
        -   *Create backups in this folder*: When enabled and a valid (=
            writable) backup folder has been specified, backup copies
            will be created before files are modified / overwritten. The
            ROMAlyzer will automatically create sub-directories inside
            the backup folder as required to *mimic* the absolute paths
            of the original files.
-   *Enable CHD manager*: Enables/disables the use of the *CHD manager*
    which will operate whenever a set contains one or more CHDs.
    -   *Flags*
        -   *Verify CHDs*: When this option is set, `chdman verify` will
            be called for each CHD the ROMAlyzer stumbles upon.
        -   *Update CHDs*: Enabling this switch causes the ROMAlyzer to
            call `chdman copy` whenever a CHD is older than the *current
            CHD version* (CHD v5).
    -   *Paths*
        -   *CHD manager (chdman)*: Specify the path to the `chdman`
            executable file (mandatory).
        -   *Temporary working directory*: This folder will be used to
            store temporary data when working on CHDs.
-   *Enable set rewriter / collection rebuilder*: Enables/disables the
    *set rewriter* and *collection rebuilder* features (the latter also
    requires the check-sum database!).
    -   *Flags*
        -   *Rewrite while analyzing*: When this option is set, the
            ROMAlyzer will automatically run the *set rewriter* for each
            set it has successfully analyzed. Otherwise the *set
            rewriter* can only be triggered manually through the
            analyzer report\'s context-menu.
        -   *Good dumps only*: Sets will only be rewritten automatically
            when all their dumps are considered *good* (recommended).
            This setting is only relevant when *Rewrite while analyzing*
            is enabled. You can always trigger set rewriting *manually*
            from the context menu, though.
        -   *Self-contained*: Self-contained sets will contain **all**
            ROMs that a set requires and will thus not need any parent
            sets to work. However, we recommend disabling this (as it
            takes a lot more disk space than is actually required),
            causing the *set rewriter* to produce *space-efficient* sets
            which will automatically be *merged* (by the emulator, upon
            loading) with the required ROMs from its parent(s) (the
            search is hierarchical, so ROMs could also be in the
            *parent\'s parent* - the depth of the hierarchy is
            theoretically unlimited, but as far as we can tell it\'s not
            more than 1 or 2 levels in *real world*).
        -   *Abort on error*: When enabled (default), both the
            *set-rewriter* and the *collection rebuilder* will abort
            reproduction of a set when a file I/O error occurs upon
            reading from source data (or the dump cannot be found where
            it\'s expected according to the check-sum database),
            otherwise they will continue and try to rebuild all
            sub-sequent dumps. Note that the check-sum database could
            have records for one or more of the other required dumps
            that point to some files which are probably fine, or further
            dumps stored in the same source file (archive) could still
            be read successfully, so disabling *abort on error* can
            actually have a *positive* effect.
    -   *Reproduction*
        -   *ZIPs (built-in)*: This selects the ZIP reproduction type
            using built-in ZIP compression through *minizip*
            (recommended).
            -   *Unique CRCs*: In rare cases machines use multiple dumps
                that have the same CRC, and it **may** actually be
                sufficient to store the file only once - however, there
                are also cases where the same CRC is produced for
                different content (for example, see \'naomigd\').
                Therefore enabling this option is **not** recommended!
            -   *Compression*: Sets the compression level (0 = no
                compression / fastest, 9 = maximum compression /
                slowest, default is 6).
            -   *Add ZIP comment*: When enabled, the ROMAlyzer will add
                a small ZIP comment with the generating program\'s name
                / version and the reproduction date (i.e.
                `Created by QMC2 v0.49 (2/19/15 12:45 PM)`). Otherwise
                there\'ll be no such comment in the generated ZIP
                archives.
            -   ROM sets will be reproduced as ZIP archives named as the
                respective machines.
        -   *ZIPs (libarchive)*: This selects the ZIP reproduction type
            using external ZIP compression through *libarchive* (**this
            option is only available when support for libarchive was
            explicitly enabled during the build!**).
            -   *Unique CRCs*: In rare cases machines use multiple dumps
                that have the same CRC, and it **may** actually be
                sufficient to store the file only once - however, there
                are also cases where the same CRC is produced for
                different content (for example, see \'naomigd\').
                Therefore enabling this option is **not** recommended!
            -   *Compression*: When set to *On* compression at (ZIP
                default) level 6 will be performed, otherwise (*Off*)
                files are just stored in the ZIP with no compression
                (equivalent to compression level 0 above).
            -   ROM sets will be reproduced as ZIP archives named as the
                respective machines.
        -   *Sub-directories*: This selects the sub-directory
            reproduction type.
            -   ROM sets will be reproduced as regular files in
                sub-folders named as the respective machines.
    -   *Paths*
        -   *Output directory*: This folder is used to store all
            rewritten / exported sets (mandatory). **Important: NEVER
            use one of your primary ROM paths here!!!**
        -   *Addl. ROM path*: If checked and an *additional ROM path* is
            given (= non-empty), this will be used as a *prefixed* ROM
            path. That is, ROM paths entered here will have precedence
            and could thus be used to present *update ROMs* to the
            ROMAlyzer which will automatically be merged with the ones
            in the primary ROM path(s).
    -   *Collection rebuilder specific flags*
        -   *Use hash cache*: When this options is enabled, the
            collection rebuilder will pre-load all available check-sums
            from the database in order to speed up hash look-ups during
            rebuild operations. This will use additional memory so it\'s
            optional (about 35 MB per 100K hashes).
        -   *Dry run mode*: In dry run mode the collection rebuilder
            will not produce any output. This is good for quickly
            checking \"what if\" and for rapid generation of a fix.dat
            file.
        -   *CHD handling*: Choose the mode in which CHDs are handled.
            -   *Don\'t reproduce*: CHD files are completely ignored /
                will not be reproduced.
            -   *Create hard links*: Hard links to the source CHDs are
                created in the output path instead of copying the data.
                **This requires that the source and the target CHD paths
                are on the same file system; on Windows this will only
                work with NTFS.** The collection rebuilder will spit
                related warnings (to its log) if the files do not belong
                to the same file system, automatically falling back to
                copy mode (see *Copy files* below). This setting is
                recommended!
            -   *Create symbolic links*: Symbolic links to the source
                CHDs are created in the output path instead of copying
                the data.
            -   *Copy files*: The source CHDs are copied to the target
                CHDs.
            -   *Move files*: The source CHDs are moved / renamed to the
                target CHDs. If both the source and the target CHDs
                belong to the same file system, the source CHDs get
                quickly moved (renamed) to their target CHD names.
                Otherwise they are copied and their source files are
                removed.
-   *Enable check-sum database*: Enables/disables the use of the
    [*check-sum database*](#Check-sum_database "wikilink") which keeps
    pointers to files in your local file-system(s) and the SHA-1 /
    CRC-32 check-sums of the data they *carry*. When enabled, the
    check-sum database will be used by the ROMAlyzer as a *repository*
    for dumps not existing in the *expected* files/folders (i.e. inside
    one of your ROM paths). Note that since the scanned data is **not**
    expected to be *structured* in any way this makes for an easy-to-use
    vehicle for ROM updates (which is its main purpose). **It\'s
    important that you keep the database up-to-date because the
    ROMAlyzer *assumes* that the data is current!**
    -   *Scanned paths*: Paths listed (and enabled) here will be
        scanned. Click the *+* button to add a path, and the *-* button
        to remove all selected paths. A *running* scan needs to be
        restarted for changes to take effect!
    -   [*Incremental*](#Incremental_scans "wikilink"): When enabled,
        only files that were changed/ignored since/during the last scan
        will be scanned again and the database will be prepared
        accordingly - otherwise the database will be reinitialized
        (cleared). A *running* scan needs to be restarted for changes to
        take effect!
    -   *Deep*: When enabled (the **recommended** default), all scanned
        members of ZIP or 7z archives will be uncompressed in order to
        recalculate their check-sums (SHA-1, CRC and dump size),
        otherwise the check-sum scanner will rely on the header
        check-sums (CRC and dump size only). A *running* scan needs to
        be restarted for changes to take effect! We recommend that you
        only disable deep scans when you\'re absolutely sure that all
        scanned paths contain only *clean* archives with no data
        integrity issues! You\'ve been warned :).
        -   **IMPORTANT: The CRC and size combination is
            `<u>`{=html}not`</u>`{=html} unique, and there are even
            known CRC/size duplicates within MAME itself. 100% clean
            rebuilds can only be guaranteed for *deep* scans!**
        -   When QMC2 was built with support for *libarchive* and deep
            scans are enabled you will also have the option to scan the
            supported archive formats (ZIP and 7-zip) through libarchive
            instead of the built-in decompressors (minizip / zlib / LZMA
            lib). Since libarchive has no concept of a *header
            check-sum* non-deep scanning cannot be performed through it.
            -   Regarding libarchive\'s support for 7-zip please note
                that when archives were created with *header
                compression* turned on QMC2 will not be able read them
                through this method. Make sure you turn it off upon
                archive creation - i. e. use
                `7za a -mhc=off archive.7z *` to create an archive - or
                use the built-in support for 7-zip which reads those
                archives even with compressed headers.
    -   *Cache*: When enabled (the default is disabled), scanned
        check-sums are *cached* (held in memory) during the scan which
        will improve the overall scanning speed enormously by much
        faster hash look-ups (at the cost of additional memory usage of
        about 35 MB per 100K *scanned objects*, released after use).
    -   *Database path*: Path to the check-sum database file. A
        *running* scan needs to be restarted for changes to take effect!
    -   *Status*: Displays the current status of the database & scanner.
    -   *Scanner control*
        -   *Open / Close log*: Opens / closes the scanner log window.
        -   *Start / Stop scanner*: Starts / stops the scanner (which
            runs in a separate thread). While the scanner is running a
            *Pause* / *Resume* button will be shown right of the *Start
            / Stop scanner* button which can be used to pause / resume
            the scanner at (nearly) any time.

### Check-sum finder {#check_sum_finder}

The *check-sum finder* allows for searching an SHA-1 or CRC check-sum in
all available sets (again, the search is performed on the emulator\'s
XML data). You can use it to find where a dump is used, to qualify the
status of this dump in the respective sets and to figure out the file
locations where the dumps are actually loaded from.

The context-menu of a ROM or CHD item in the *analyzer report* has a
corresponding short-cut for finding a certain dump easily:

  -------------------------------------------------------------------------------------------
  ![ROMAlyzer check-sum search](Romalyzer-search-checksum.png "ROMAlyzer check-sum search")
  -------------------------------------------------------------------------------------------

When the [*check-sum database*](#Check-sum_database "wikilink") is
enabled the availability of the entered SHA-1 or CRC check-sum will be
indicated by displaying a colored database icon left of the *Search*
button
(`<font color="green">`{=html}`<b>`{=html}green`</b>`{=html}`</font>`{=html}
= *good*,
`<font color="red">`{=html}`<b>`{=html}red`</b>`{=html}`</font>`{=html}
= *bad*,
`<font color="gray">`{=html}`<b>`{=html}gray`</b>`{=html}`</font>`{=html}
= *unknown*). It will also show a database icon in the *Status* column
whenever it found the check-sum (**only**) in the database:

  -------------------------------------------------------------------------------------------
  ![ROMAlyzer check-sum finder](Romalyzer-checksum-finder.png "ROMAlyzer check-sum finder")
  -------------------------------------------------------------------------------------------

### Rewriting sets {#rewriting_sets}

You can enable the so called *set rewriter* in the [ROMAlyzer
settings](#ROMAlyzer_settings "wikilink") in order to recreate clean new
ZIPs or sets as regular files in machine-folders (reproduction in 7z
format is not supported). The actual rewriting of sets can either be
triggered manually through each checked set\'s context-menu in the
*analyzer report*, or automatically *while analyzing*.

  -------------------------------------------------------------------------------------------------------
  ![ROMAlyzer rewrite set context-menu](Romalyzer-rewrite-set.png "ROMAlyzer rewrite set context-menu")
  -------------------------------------------------------------------------------------------------------

Important things to note about the *set rewriter*:

-   **Take backups of your primary ROM data before you replace it with
    the ZIPs created by the *set rewriter*!**
-   **NEVER use one of your primary ROM paths as the *output directory*
    for the *set rewriter*!!!**
-   When the source data is bad and/or incomplete, the results will not
    be better. So, first get your ROM sets *working* before you even
    dare to run the *set rewriter* in order to clean them up!
-   As a general rule of thumb you should rewrite all *clone* sets
    whenever you rewrite a *parent* set (this is to avoid possible merge
    conflicts when parent/clone relationships have been reorganized by
    the MAME devs).
-   When you have update ROMs, you can point the *set rewriter* to them
    (see *Additional ROM path* in the [ROMAlyzer
    settings](#ROMAlyzer_settings "wikilink")) or use the [check-sum
    database](#Check-sum_database "wikilink") to make them available for
    rewriting.
    -   The *additional ROM path* takes a semicolon-separated list of
        paths in the same way as MAME accepts it for the `rompath`
        option (the resulting ROM path will be *prefixed* with the
        additional path(s) you enter here, so they have precedence).
    -   Although both approaches can be used in parallel, we recommend
        to disable the *additional ROM path* setting and to instead
        enable/use the newer [check-sum
        database](#Check-sum_database "wikilink") because it\'s much
        more powerful and flexible.

Now, when you hit the *Rewrite set* context-menu action, you\'ll find
this in the log:

`19:54:23.773: set rewriter: rewriting space-efficient set 'frogger' to '/home/games/mame/export/frogger.zip'`\
`19:54:23.773: set rewriter: loading 'frogger.607' with CRC '05f7d883' from '/home/games/mame/roms/frogger.zip' as 'frogger.607'`\
`19:54:23.775: set rewriter: loading 'frogger.610' with CRC '31d7eb27' from '/home/games/mame/roms/frogger.zip' as 'frogger.610'`\
`19:54:23.777: set rewriter: loading 'pr-91.6l' with CRC '413703bf' from '/home/games/mame/roms/frogger.zip' as 'pr-91.6l'`\
`19:54:23.779: set rewriter: loading 'frogger.26' with CRC '597696d6' from '/home/games/mame/roms/frogger.zip' as 'frogger.26'`\
`19:54:23.780: set rewriter: loading 'frogger.609' with CRC '7380a48f' from '/home/games/mame/roms/frogger.zip' as 'frogger.609'`\
`19:54:23.782: set rewriter: loading 'frsm3.7' with CRC 'aca22ae0' from '/home/games/mame/roms/frogger.zip' as 'frsm3.7'`\
`19:54:23.784: set rewriter: loading 'frogger.27' with CRC 'b6e6fcc3' from '/home/games/mame/roms/frogger.zip' as 'frogger.27'`\
`19:54:23.785: set rewriter: loading 'frogger.608' with CRC 'e8ab0256' from '/home/games/mame/roms/frogger.zip' as 'frogger.608'`\
`19:54:23.787: set rewriter: loading 'frogger.606' with CRC 'f524ee30' from '/home/games/mame/roms/frogger.zip' as 'frogger.606'`\
`19:54:23.788: set rewriter: writing new space-efficient set 'frogger' in '/home/games/mame/export/frogger.zip'`\
`19:54:23.789: set rewriter: deflating 'frogger.26' (uncompressed size: 4.00 KB)`\
`19:54:23.791: set rewriter: deflating 'frogger.27' (uncompressed size: 4.00 KB)`\
`19:54:23.792: set rewriter: deflating 'frogger.606' (uncompressed size: 2.00 KB)`\
`19:54:23.794: set rewriter: deflating 'frogger.607' (uncompressed size: 2.00 KB)`\
`19:54:23.796: set rewriter: deflating 'frogger.608' (uncompressed size: 2.00 KB)`\
`19:54:23.797: set rewriter: deflating 'frogger.609' (uncompressed size: 2.00 KB)`\
`19:54:23.799: set rewriter: deflating 'frogger.610' (uncompressed size: 2.00 KB)`\
`19:54:23.800: set rewriter: deflating 'frsm3.7' (uncompressed size: 4.00 KB)`\
`19:54:23.802: set rewriter: deflating 'pr-91.6l' (uncompressed size: 0.03 KB)`\
`19:54:23.804: set rewriter: new space-efficient set 'frogger' in '/home/games/mame/export/frogger.zip' successfully created`\
`19:54:23.804: set rewriter: done (rewriting space-efficient set 'frogger' to '/home/games/mame/export/frogger.zip')`

Comparing this with rewriting a clone set (*froggers*) which merges some
ROMs from its parent (*frogger*) you\'ll notice that *redundant files*
will be removed automatically. That\'s what *space-efficient
reproduction* means:

`19:55:33.641: set rewriter: rewriting space-efficient set 'froggers' to '/home/games/mame/export/froggers.zip'`\
`19:55:33.642: set rewriter: loading 'vid_h2.bin' with CRC '04c027a5' from '/home/games/mame/roms/froggers.zip' as 'vid_h2.bin'`\
`19:55:33.643: set rewriter: loading 'frogger.607' with CRC '05f7d883' from '/home/games/mame/roms/frogger.zip' as 'frogger.607'`\
`19:55:33.644: set rewriter: loading 'frogger.610' with CRC '31d7eb27' from '/home/games/mame/roms/frogger.zip' as 'frogger.610'`\
`19:55:33.645: set rewriter: loading 'pr-91.6l' with CRC '413703bf' from '/home/games/mame/roms/frogger.zip' as 'pr-91.6l'`\
`19:55:33.647: set rewriter: loading 'vid_f2.bin' with CRC '637a2ff8' from '/home/games/mame/roms/froggers.zip' as 'vid_f2.bin'`\
`19:55:33.649: set rewriter: loading 'epr-1036.1k' with CRC '658745f8' from '/home/games/mame/roms/froggers.zip' as 'epr-1036.1k'`\
`19:55:33.650: set rewriter: loading 'frogger.609' with CRC '7380a48f' from '/home/games/mame/roms/frogger.zip' as 'frogger.609'`\
`19:55:33.652: set rewriter: loading 'vid_l2.bin' with CRC '8a4389e1' from '/home/games/mame/roms/froggers.zip' as 'vid_l2.bin'`\
`19:55:33.653: set rewriter: loading 'vid_d2.bin' with CRC 'c103066e' from '/home/games/mame/roms/froggers.zip' as 'vid_d2.bin'`\
`19:55:33.655: set rewriter: loading 'frogger.608' with CRC 'e8ab0256' from '/home/games/mame/roms/frogger.zip' as 'frogger.608'`\
`19:55:33.659: set rewriter: loading 'vid_e2.bin' with CRC 'f08bc094' from '/home/games/mame/roms/froggers.zip' as 'vid_e2.bin'`\
`19:55:33.661: set rewriter: loading 'vid_j2.bin' with CRC 'fbdfbe74' from '/home/games/mame/roms/froggers.zip' as 'vid_j2.bin'`\
`19:55:33.663: set rewriter: removing redundant file 'frogger.608' with CRC 'e8ab0256' from output data`\
`19:55:33.663: set rewriter: removing redundant file 'frogger.609' with CRC '7380a48f' from output data`\
`19:55:33.663: set rewriter: removing redundant file 'frogger.610' with CRC '31d7eb27' from output data`\
`19:55:33.663: set rewriter: removing redundant file 'frogger.607' with CRC '05f7d883' from output data`\
`19:55:33.664: set rewriter: removing redundant file 'pr-91.6l' with CRC '413703bf' from output data`\
`19:55:33.664: set rewriter: writing new space-efficient set 'froggers' in '/home/games/mame/export/froggers.zip'`\
`19:55:33.665: set rewriter: deflating 'epr-1036.1k' (uncompressed size: 2.00 KB)`\
`19:55:33.667: set rewriter: deflating 'vid_d2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.669: set rewriter: deflating 'vid_e2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.670: set rewriter: deflating 'vid_f2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.671: set rewriter: deflating 'vid_h2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.672: set rewriter: deflating 'vid_j2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.674: set rewriter: deflating 'vid_l2.bin' (uncompressed size: 2.00 KB)`\
`19:55:33.675: set rewriter: new space-efficient set 'froggers' in '/home/games/mame/export/froggers.zip' successfully created`\
`19:55:33.675: set rewriter: done (rewriting space-efficient set 'froggers' to '/home/games/mame/export/froggers.zip')`

This is contrary to *self-contained reproduction* which would keep those
files and store them in the resulting ZIP:

`08:16:54.874: set rewriter: rewriting self-contained set 'froggers' to '/home/games/mame/export/froggers.zip'`\
`08:16:54.875: set rewriter: loading 'vid_h2.bin' with CRC '04c027a5' from '/home/games/mame/roms/froggers.zip' as 'vid_h2.bin'`\
`08:16:54.878: set rewriter: loading 'frogger.607' with CRC '05f7d883' from '/home/games/mame/roms/frogger.zip' as 'frogger.607'`\
`08:16:54.879: set rewriter: loading 'frogger.610' with CRC '31d7eb27' from '/home/games/mame/roms/frogger.zip' as 'frogger.610'`\
`08:16:54.880: set rewriter: loading 'pr-91.6l' with CRC '413703bf' from '/home/games/mame/roms/frogger.zip' as 'pr-91.6l'`\
`08:16:54.882: set rewriter: loading 'vid_f2.bin' with CRC '637a2ff8' from '/home/games/mame/roms/froggers.zip' as 'vid_f2.bin'`\
`08:16:54.883: set rewriter: loading 'epr-1036.1k' with CRC '658745f8' from '/home/games/mame/roms/froggers.zip' as 'epr-1036.1k'`\
`08:16:54.885: set rewriter: loading 'frogger.609' with CRC '7380a48f' from '/home/games/mame/roms/frogger.zip' as 'frogger.609'`\
`08:16:54.887: set rewriter: loading 'vid_l2.bin' with CRC '8a4389e1' from '/home/games/mame/roms/froggers.zip' as 'vid_l2.bin'`\
`08:16:54.888: set rewriter: loading 'vid_d2.bin' with CRC 'c103066e' from '/home/games/mame/roms/froggers.zip' as 'vid_d2.bin'`\
`08:16:54.890: set rewriter: loading 'frogger.608' with CRC 'e8ab0256' from '/home/games/mame/roms/frogger.zip' as 'frogger.608'`\
`08:16:54.891: set rewriter: loading 'vid_e2.bin' with CRC 'f08bc094' from '/home/games/mame/roms/froggers.zip' as 'vid_e2.bin'`\
`08:16:54.893: set rewriter: loading 'vid_j2.bin' with CRC 'fbdfbe74' from '/home/games/mame/roms/froggers.zip' as 'vid_j2.bin'`\
`08:16:54.895: set rewriter: writing new self-contained set 'froggers' in '/home/games/mame/export/froggers.zip'`\
`08:16:54.897: set rewriter: deflating 'epr-1036.1k' (uncompressed size: 2.00 KB)`\
`08:16:54.901: set rewriter: deflating 'frogger.607' (uncompressed size: 2.00 KB)`\
`08:16:54.905: set rewriter: deflating 'frogger.608' (uncompressed size: 2.00 KB)`\
`08:16:54.907: set rewriter: deflating 'frogger.609' (uncompressed size: 2.00 KB)`\
`08:16:54.909: set rewriter: deflating 'frogger.610' (uncompressed size: 2.00 KB)`\
`08:16:54.911: set rewriter: deflating 'pr-91.6l' (uncompressed size: 0.03 KB)`\
`08:16:54.913: set rewriter: deflating 'vid_d2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.915: set rewriter: deflating 'vid_e2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.917: set rewriter: deflating 'vid_f2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.919: set rewriter: deflating 'vid_h2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.920: set rewriter: deflating 'vid_j2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.922: set rewriter: deflating 'vid_l2.bin' (uncompressed size: 2.00 KB)`\
`08:16:54.924: set rewriter: new self-contained set 'froggers' in '/home/games/mame/export/froggers.zip' successfully created`\
`08:16:54.924: set rewriter: done (rewriting self-contained set 'froggers' to '/home/games/mame/export/froggers.zip')`

You can also rewrite sets that are actually ***not available***in your
ROM path in case the [\'\'check-sum
database\'\'](#Check-sum_database "wikilink") is enabled and pointers to
all corresponding dumps***are available*** in the database. The
ROMAlyzer will indicate this by adding database icons for dumps it could
find (only) in the database:

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ![ROMAlyzer report for items referred to by the check-sum database](Romalyzer-report-from-db.png "ROMAlyzer report for items referred to by the check-sum database")
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Don\'t get this screen shot wrong: although it looks as if the sets
are in a good shape they are *not available* in the ROM path!**

The ROMAlyzer log will indicate this by showing messages similar to this
one instead of the typical *loading* messages when analyzing a set:

`15:16:00.476: check-sum database: using member '``<source_file>`{=html}`' from archive '``<source_archive>`{=html}`' with SHA-1 '``<sha1>`{=html}`' and CRC '``<crc>`{=html}`' as '``<target_file>`{=html}`'`

In order to make them available to the emulator we\'d have to *rewrite*
the sets and copy the results to one of our ROM paths.

**Notes:**

-   If you plan to rewrite your complete ROM collection (i.e. to clean
    it up from obsolete stuff), **\'\'move**\'\' all ROM files away from
    your primary ROM path(s) to one or more backup folders, then scan
    these backup folders with the check-sum scanner and let the analyzer
    rewrite all sets afterwards. Doing so not only ensures that you have
    a backup but also causes the rewritten sets to be reshuffled from
    pointers in the database and to not be checked again in the analysis
    step, which the check-sum scanner already did for us. It\'s usually
    faster this way (especially when you do this several times with
    different reproduction settings), however, it depends on a number of
    local parameters like the OS, the file-system in use or the overall
    (I/O) performance, and scanning alone also takes its time. But
    there\'s another important advantage of this approach: **renamed
    sets will automatically be *fixed***.
-   However, the set-rewriter wasn\'t really designed / optimized for
    this kind of job and may be too slow for you. You **should** use the
    new [*ROM collection
    rebuilder*](#ROM_collection_rebuilder "wikilink") sub-feature
    instead which was specifically designed for this purpose (and more)!

### ROMAlyzer tools {#romalyzer_tools}

In *system-mode* you\'ll find this tool-button left of the *Analyze*
button with an attached menu containing related tools:

  --------------------------------------------------------------------------
  ![ROMAlyzer tools menu](Romalyzer-tools-menu.png "ROMAlyzer tools menu")
  --------------------------------------------------------------------------

Tool-menu item descriptions:

-   *Import from data file*: This will import the names of all sets
    contained in a specified *data file* which is assumed to be in
    [*clrmamepro*](http://mamedev.emulab.it/clrmamepro/) compatible
    fix.dat format! Importing in this context means that the set names
    will be used as the ROMAlyzer\'s *match patterns*. Any set names in
    the fix.dat that are unknown / not valid for the emulator in use
    will be dropped silently.
-   *Export to data file*: If one or more analyzed sets contain any bad
    or missing dumps, this item will be enabled and could be used to
    create a [*clrmamepro*](http://mamedev.emulab.it/clrmamepro/)
    compatbile fix.dat data file. Note that this will only cover those
    sets which are currently part of the *analyzer report*!

### Check-sum database {#check_sum_database}

The check-sum database is used to store & retrieve pointers to files in
your local file-system(s) and the SHA-1 / CRC-32 check-sums of the data
they *carry*. When this feature is enabled in the [ROMAlyzer
settings](#ROMAlyzer_settings "wikilink"), the check-sum database will
be used by the [*check-sum finder*](#Check-sum_finder "wikilink") and
the [*set rewriter*](#Rewriting_sets "wikilink") as a *fall back
repository* for dumps that don\'t exist inside one of your ROM paths
(but do exist elsewhere perhaps, i.e. in a ROM update folder or a backup
folder).

The [*ROM collection rebuilder*](#ROM_collection_rebuilder "wikilink")
even uses this database as the **only** source of information. It\'s
thus only available when the check-sum database is enabled.

Scanned data is **not** expected to be *structured* in any way, so this
allows for easy ROM updates which is what this feature has been mainly
implemented for :).

Included folders (and their sub-folders) will be scanned for **all
files** they contain, and each file will be scanned individually
depending on what *type* of file it is:

-   *ZIP scan*: reads all data in all members contained in ZIP archives
    and calculates their check-sums (SHA-1, CRC-32 and size) if *deep
    scan* is enabled, otherwise relies on the ZIP header check-sums
    (CRC-32 and size)
-   *7Z scan*: reads all data in all members contained in 7-zip archives
    and calculates their check-sums (SHA-1, CRC-32 and size) if *deep
    scan* is enabled, otherwise relies on the 7-zip header check-sums
    (CRC-32 and size)
-   *CHD scan*: reads CHD header information and relies on the
    check-sums it contains (SHA-1 and size)
-   *File scan*: reads all data in *regular* files (= not a ZIP, 7-zip
    or CHD) and calculates the check-sums (SHA-1, CRC-32 and size)

**It\'s important that you keep the database up-to-date because the
ROMAlyzer *assumes* that its data is *current*!**

So keep an eye on the *age of stored data* and rescan the involved
folders whenever you update any files in them.

**Also, please note that *nested* ZIP or 7Z archives (i.e. a ZIP in a
ZIP in a ZIP\...) aren\'t really supported by the scanner. They are seen
as *regular* archive members, so their check-sums wouldn\'t be very
useful for us.**

You can start / stop (or pause / resume) the scanner from the *Scanner
control* on the [ROMAlyzer settings](#ROMAlyzer_settings "wikilink")
page:

  ----------------------------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------
  ![ROMAlyzer check-sum scanner control (scanning)](Romalyzer-checksum-scanner-control-scanning.png "ROMAlyzer check-sum scanner control (scanning)")   ![ROMAlyzer check-sum scanner control (idle)](Romalyzer-checksum-scanner-control-idle.png "ROMAlyzer check-sum scanner control (idle)")
  ----------------------------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------

The scanner runs in a separate thread to not interfere with the GUI. It
has its own log which you can open / close on demand:

  -----------------------------------------------------------------------------------------------------------------------
  ![ROMAlyzer check-sum scanner log](Romalyzer-checksum-scanner-log.png "ROMAlyzer check-sum scanner log"){width="600"}
  -----------------------------------------------------------------------------------------------------------------------

#### Incremental scans {#incremental_scans}

When the scanner\'s *Incremental* switch is enabled, only files that
were changed since the last scan - or ignored during the last scan
because the checks-sums they carried were duplicates in the database -
will be scanned again. The decision is made by comparing the time stamp
of the last scan with each file\'s modification time.

Also, *obsolete* entries (= files that are no longer contained in the
*scanned paths*) and *outdated* ones (= files that have changed since
the last scan) will automatically be removed from the database during
the preparation steps that are performed in this mode before the actual
scanning starts. This requires reading all rows in the database once (in
preparation step 1) to find all the stored paths, of course, and may
take some time depending on the size of the database.

Note that in case of ZIP- or 7z-archives, the modification time of the
archive file (**NOT the modification times of the contained files!**) is
used to find out if something changed. So in case an archive is updated
without changing the modification time, the check-sum scanner will
assume that the file wasn\'t changed and thus remove it from the list of
(re-)scanned files. To avoid this, make sure that you

-   have set up system date and time correctly to avoid general clock
    skew issues
-   use tools that cleanly update the archive\'s modification time when
    changing its contents (**tools that don\'t do this should be fixed
    ASAP!**)
-   `touch` the files in question as last resort like so:
    `find /folder/where/rom/updates/are/stored -exec touch {} \;` (this
    example would force a rescan of the complete folder and its
    sub-folders by running `touch` on every contained file)

We generally recommend that you keep *incremental scanning* enabled at
all time (it is enabled by default), except if you explicitly want/need
to recreate the database from scratch for whatever reason. One possible
reason could be that you know that nearly every file in the scanned
paths was changed (i.e. after ROM sets were rebuilt), in which case
it\'s **much** faster to switch off incremental scanning temporarily,
start the scanner (which will simply recreate the database from scratch
to prepare a full scan) and switch incremental scanning on again, than
to let the scanner remove all entries via expensive database
transactions.

### ROM collection rebuilder {#rom_collection_rebuilder}

The *ROM collection rebuilder* is a ROMAlyzer sub-feature which was
specifically designed to - as the name suggests - rebuild complete ROM
collections from scratch in the background. The rebuilding process runs
in a separate thread so that the (potentially heavy) CPU and I/O load it
might generate has no impact on the GUI.

This feature is **fully dependent on the [check-sum
database](#Check-sum_database "wikilink")** and uses the pointers the
database has to offer for available dumps in order to reshuffle newly
created sets. So it will **only** work as expected when the check-sum
database has been filled with the required data by scanning your ROM /
backup / update folder(s)!

Despite this difference to the
[set-rewriter](#Rewriting_sets "wikilink") it basically has similar
functionality and shares most settings with it - only the *additional
ROM path* setting and the *good dumps only* switch are ignored by the
ROM collection rebuilder, because it only uses the check-sum database
for finding dumps and it will reproduce what\'s available, regardless of
missing dumps. Also, *rewrite while analyzing* is obviously not
applicable to the ROM collection rebuilder since it doesn\'t *analyze*
anything. All other settings have the same meaning in both the
set-rewriter and the ROM collection rebuilder.

Rebuilding can be performed according to the XML from the *current
default emulator* (the one you\'re using in QMC2) or any *foreign* XML
read from an external file. In particular, you can use the [DATs / XMLs
from *progetto-SNAPS*](http://www.progettosnaps.net/dats_en.html) to
rebuild a ROM collection valid for the respective emulator version
(provided the required dumps exist in your *ROM vault* and you\'ve
scanned the relevant folder(s), of course). You can also use a
[*clrmamepro*](http://mamedev.emulab.it/clrmamepro/) compatible fix.dat
data file as input for the rebuilder, of course.

When running in software-mode (called *software collection rebuilder* in
this case) you can also use software-list hash XML files here, so
rebuilding is automatically limited to the chosen software-list.

This approach should also work fine with XML from any *foreign emulator*
as long as its XML format is MAME-compatible! However, this hasn\'t been
tested yet. So if you do, please [let us
know](About_QMC2#Contact_and_contributions "wikilink") your results!

Besides system- and software-modes, the collection rebuilder can be used
in two different operation modes:

-   *Rebuild mode*: This is the normal mode in which the collection
    rebuilder will actually produce new sets on disk.
-   *Dry run mode*: In dry run mode the collection rebuilder will not
    produce any output. It can be used to quickly check \"what if\"
    (before running a time consuming rebuild operation) or to rapidly
    create a fix.dat file.

**Note that whatever the current mode may be, when the collection
rebuilder gets called through a UI integration feature (i.e. context
menu actions) it will run the job in the currently set operation mode.**

The following screen shot shows the collection rebuilder in action while
rebuilding ROM sets for the current default emulator:

  ---------------------------------------------------------------------------------------------------------
  ![ROM collection rebuilder](Romalyzer-collection-rebuilder.png "ROM collection rebuilder"){width="600"}
  ---------------------------------------------------------------------------------------------------------

To use an external XML file as input for the ROM collection rebuilder,
use the drop-down menu at the top of the dialog and choose \"Select XML
file\...\". Every file you select will be added to the drop-down list so
you can easily reuse it later:

  ---------------------------------------------------------------------------------------------------------
  ![XML source selection](Romalyzer-collection-rebuilder-xml-source-selection.png "XML source selection")
  ---------------------------------------------------------------------------------------------------------

Whenever an external XML source is chosen in the drop-down menu,
additional entry fields will be shown to allow for overwriting the *XML
entity names* that define *sets*, *ROMs* and *disks*. You\'ll also find
a removal tool-button right of the drop-down menu in this case. Clicking
it will delete the current XML source from the list:

  ----------------------------------------------------------------------------------------------------------------------------------
  ![Specifying XML entity names](Romalyzer-collection-rebuilder-foreign-xml-source.png "Specifying XML entity names"){width="800"}
  ----------------------------------------------------------------------------------------------------------------------------------

Clicking *Start rebuilding* / *Start dry run* will start the rebuild /
dry run operation and its activity will be written to the log. All
generated files will be written to the set-rewriter\'s *output
directory* (see [ROMAlyzer settings](#ROMAlyzer_settings "wikilink")),
potentially **overwriting files that might reside in this folder!**

You can pause / resume running rebuilds / dry runs as well as stop them
at (nearly) any time. Pausing and stopping are asynchronous operations,
meaning that the collection rebuilder will first finish the set that
it\'s currently rebuilding in order to have a clean checkpoint for a
later restart.

The meaning of the checkpoint indication in the drop-down list is as
follows:

-   ![Checkpoint
    available](checkpoint.png "Checkpoint available"){width="16"}: A
    checkpoint has been stored for this XML source because a previous
    rebuild / dry run (with this XML source as input) was prematurely
    interrupted. You can restart from this checkpoint, and you will
    therefore be asked if you want to do so as soon as you click *Start
    rebuilding* or *Start dry run*!
-   ![No checkpoint
    available](no_checkpoint.png "No checkpoint available"){width="16"}:
    There is no checkpoint for this XML source, either because a rebuild
    / dry run (with this XML source as input) hasn\'t been run before or
    the previous rebuild / dry run was completed.

You can optionally enable the use of a *filter expression* (Qt regular
expression, see [QRegExp](http://doc.qt.io/qt-4.8/qregexp.html) for
details) in order to *include* or *exclude* sets whose IDs match the
given pattern. The pattern syntaxes you can choose from correspond to
the [QRegExp::PatternSyntax
enum](http://doc.qt.io/qt-4.8/qregexp.html#PatternSyntax-enum). The
*exact match* toggle button (![Exact match
icon](exactmatch.png "Exact match icon"){width="16"}) decides if the
filter expression has to **match exactly** (enabled), or if we\'re
searching for **matching sub-strings** (disabled).

When the XML source is the current default emulator you will also be
able to filter the exported sets by their ROM states when enabling
*filter states*. If enabled, a set will be included in the rebuild
process only when its state is among the *checked* ones.

The ![Missing dumps viewer
icon](missing_dumps_viewer_icon.png "Missing dumps viewer icon"){width="16"}-button
in the lower right corner will open the *missing dumps viewer* which
contains a list of missing ROMs and disks for the currently active or
last rebuild / dry run operation:

  ---------------------------------------------------------------------------------------
  ![Missing dumps viewer](Missing-dumps-viewer.png "Missing dumps viewer"){width="800"}
  ---------------------------------------------------------------------------------------

Clicking *Export to data file* will open a browser to select a file name
used to export the missing dumps as a
[*clrmamepro*](http://mamedev.emulab.it/clrmamepro/) compatible fix.dat
data file. When *Selected dumps only* is enabled, only those dumps that
are selected in the list will be exported, otherwise all missing dumps
will be included in the export.

Additional notes:

-   When rebuilding sets in reproduction mode *directories* you should
    enable *self-contained* because a number of MAME drivers appear to
    have issues with *merging* dumps from parents when they aren\'t
    stored in ZIP (or 7Z) archives.
-   For ZIP reproduction we recommend disabling *self-contained* which
    will result in *space-efficient* sets.

#### Video tutorial {#video_tutorial}

There\'s also a 15 minute video tutorial on *using the check-sum scanner
and the collection rebuilder* - see
[here](http://qmc2.batcom-it.net/videos/#video1)!

## Cache files / folders {#cache_files_folders}

QMC2 uses a number of so called `<i>`{=html}cache files /
folders`</i>`{=html} to speed up loading whenever possible. So instead
of asking the emulator over and over again (or loading data from the
internet), relevant data is stored on disk and reused when available and
`<i>`{=html}up-to-date`</i>`{=html}. The following table lists all of
these caches:

+----------------------+----------------------+----------------------+
| Cache name\          | Default path\        | Description\         |
| \-\-\--              | \-\-\--              | \-\-\--              |
+:=====================+:=====================+:=====================+
| `<i>`{=html}ROM      | `<co                 | The `<i>`{=html}ROM  |
| state                | nfig_path>/mame.rsc` | state                |
| cache`</i>`{=html}   |                      | cache`</i>`{=html}   |
|                      |                      | is used to quickly   |
|                      |                      | restore the          |
|                      |                      | individual [ROM      |
|                      |                      | state                |
|                      |                      | s](#ROM-_and_softwar |
|                      |                      | e-states "wikilink") |
|                      |                      | of all sets when     |
|                      |                      | loading the          |
|                      |                      | machine-list views.  |
+----------------------+----------------------+----------------------+
| `<i>`{=html}XML      | `<config_path        | The `<i>`{=html}XML  |
| cache                | >/mame-xml-cache.db` | cache                |
| d                    |                      | d                    |
| atabase`</i>`{=html} |                      | atabase`</i>`{=html} |
|                      |                      | replaces the former  |
|                      |                      | `<i>`{=html}XML data |
|                      |                      | cache`</i>`{=html}   |
|                      |                      | file and is used to  |
|                      |                      | store & retrieve     |
|                      |                      | per-machine XML data |
|                      |                      | on demand very       |
|                      |                      | quickly. Unnecessary |
|                      |                      | white-space is       |
|                      |                      | stripped from the    |
|                      |                      | XML data before      |
|                      |                      | it\'s stored in the  |
|                      |                      | database.            |
+----------------------+----------------------+----------------------+
| `<i>`{=html}Machine  | `<co                 | The                  |
| list                 | nfig_path>/mame.mlc` | `<i>`{=html}machine  |
| cache`</i>`{=html}   |                      | list                 |
|                      |                      | cache`</i>`{=html}   |
|                      |                      | (aka MLC) represents |
|                      |                      | the relevant excerpt |
|                      |                      | (parsed from the XML |
|                      |                      | data) which is       |
|                      |                      | displayed in the     |
|                      |                      | columns of all       |
|                      |                      | machine list views.  |
|                      |                      | Its format is purely |
|                      |                      | internal and may     |
|                      |                      | change at any time.  |
+----------------------+----------------------+----------------------+
|                      | `<config_path        | This is the          |
|                      | >/mame.mlc.filtered` | *filtered* version   |
|                      |                      | of the machine list  |
|                      |                      | cache, exclusively   |
|                      |                      | used by QMC2 Arcade  |
|                      |                      | (optional). You have |
|                      |                      | to create and update |
|                      |                      | it manually through  |
|                      |                      | the *Machine list    |
|                      |                      | filter* page on the  |
|                      |                      | [*Arcade mode setup* |
|                      |                      | dialog](#Arca        |
|                      |                      | de_mode "wikilink"). |
+----------------------+----------------------+----------------------+
| `<i>`{=html}Machine  | `<config_path>/m     | The                  |
| list                 | ame-machine-list.db` | `<i>`{=html}machine  |
| d                    |                      | list                 |
| atabase`</i>`{=html} |                      | d                    |
|                      |                      | atabase`</i>`{=html} |
|                      |                      | (aka MLDB) is the    |
|                      |                      | SQLite3 database     |
|                      |                      | version of the       |
|                      |                      | *machine list        |
|                      |                      | cache*, used by      |
|                      |                      | custom machine list  |
|                      |                      | views.               |
+----------------------+----------------------+----------------------+
| `<i>`                | `<config_path        | The                  |
| {=html}Software-list | >/mame-swl-cache.db` | `<i>`                |
| XML cache            |                      | {=html}software-list |
| d                    |                      | XML cache            |
| atabase`</i>`{=html} |                      | d                    |
|                      |                      | atabase`</i>`{=html} |
|                      |                      | replaces the former  |
|                      |                      | `<i>`                |
|                      |                      | {=html}software-list |
|                      |                      | cache`</i>`{=html}   |
|                      |                      | file and is used to  |
|                      |                      | store & retrieve     |
|                      |                      | software XML data on |
|                      |                      | demand very quickly. |
|                      |                      | Unnecessary          |
|                      |                      | white-space is       |
|                      |                      | stripped from the    |
|                      |                      | software-list XML    |
|                      |                      | data before it\'s    |
|                      |                      | stored in the        |
|                      |                      | database.            |
+----------------------+----------------------+----------------------+
| `<i>`{=html}Icon     | `<config_path>       | The `<i>`{=html}icon |
| cache                | /mame-icon-cache.db` | cache                |
| d                    |                      | d                    |
| atabase`</i>`{=html} |                      | atabase`</i>`{=html} |
|                      |                      | stores decompressed  |
|                      |                      | icon data (SQLite3   |
|                      |                      | *blobs* in ICO       |
|                      |                      | format) already      |
|                      |                      | *mapped* to machine  |
|                      |                      | IDs in order to      |
|                      |                      | speed up loading     |
|                      |                      | them.                |
+----------------------+----------------------+----------------------+
| `<i>`{               | `<config_pa          | Software-states,     |
| =html}Software-state | th>/sw-state-cache/` | indicated as icons   |
| cache`</i>`{=html}   |                      | in                   |
|                      |                      | [soft                |
|                      |                      | ware-lists](#Softwar |
|                      |                      | e_lists "wikilink"), |
|                      |                      | are cached in the    |
|                      |                      | `<i>`{               |
|                      |                      | =html}software-state |
|                      |                      | cache`</i>`{=html}   |
|                      |                      | folder containing    |
|                      |                      | cache files for all  |
|                      |                      | software-lists that  |
|                      |                      | have already been    |
|                      |                      | checked              |
|                      |                      | (`<s                 |
|                      |                      | oftware_list>.ssc`). |
+----------------------+----------------------+----------------------+
| `<i>`{=html}YouTube  | `<co                 | The                  |
| cache`</i>`{=html}   | nfig_path>/youtube/` | `<i>`{=html}YouTube  |
|                      |                      | cache`</i>`{=html}   |
|                      |                      | folder is used to    |
|                      |                      | store preview-images |
|                      |                      | (`<video_id>.png`)   |
|                      |                      | and meta-data for    |
|                      |                      | `<i>`{=html}attached |
|                      |                      | videos`</i>`{=html}  |
|                      |                      | that were loaded     |
|                      |                      | from YouTube and     |
|                      |                      | displayed in / used  |
|                      |                      | by the [video        |
|                      |                      | player](#YouTube_v   |
|                      |                      | ideos_and_local_movi |
|                      |                      | e_files "wikilink"). |
|                      |                      | The folder also      |
|                      |                      | contains the         |
|                      |                      | *YouTube index* (or  |
|                      |                      | *YouTube video info  |
|                      |                      | cache*) file         |
|                      |                      | (`<variant>.yti`)    |
|                      |                      | which contains the   |
|                      |                      | meta-data and image  |
|                      |                      | assignments.         |
+----------------------+----------------------+----------------------+

Besides these caches there are also databases for other stuff:

+----------------------+----------------------+----------------------+
| Database name\       | Default path\        | Description\         |
| \-\-\--              | \-\-\--              | \-\-\--              |
+:=====================+:=====================+:=====================+
| `<i>`{=html}User     | `<config_path        | This SQLite 3        |
| data                 | >/mame-user-data.db` | database is used to  |
| d                    |                      | store & retrieve     |
| atabase`</i>`{=html} |                      | rank information and |
|                      |                      | personal comments    |
|                      |                      | per machine. This    |
|                      |                      | database also stores |
|                      |                      | *hidden              |
|                      |                      | software-lists*,     |
|                      |                      | *software favorites* |
|                      |                      | and pointers to      |
|                      |                      | scanned *system- and |
|                      |                      | software-manuals*    |
|                      |                      | per system in        |
|                      |                      | separate tables.     |
+----------------------+----------------------+----------------------+
| `                    | `<config_path>/<v    | This SQLite 3        |
| <i>`{=html}Check-sum | ariant>-checksum.db` | database is used by  |
| database             |                      | the                  |
| (s                   |                      | [ROMAlyzer](#Analy   |
| ystems)`</i>`{=html} |                      | zing_sets_with_the_R |
|                      |                      | OMAlyzer "wikilink") |
|                      |                      | in *system-mode* to  |
|                      |                      | store & retrieve     |
|                      |                      | paths to dumps       |
|                      |                      | available in your    |
|                      |                      | file-system by SHA-1 |
|                      |                      | and/or CRC.          |
+----------------------+----------------------+----------------------+
| `                    | `<conf               | This SQLite 3        |
| <i>`{=html}Check-sum | ig_path>/<variant>-s | database is used by  |
| database             | oftware-checksum.db` | the                  |
| (so                  |                      | [ROMAlyzer](#Analy   |
| ftware)`</i>`{=html} |                      | zing_sets_with_the_R |
|                      |                      | OMAlyzer "wikilink") |
|                      |                      | in *software-mode*   |
|                      |                      | to store & retrieve  |
|                      |                      | paths to dumps       |
|                      |                      | available in your    |
|                      |                      | file-system by SHA-1 |
|                      |                      | and/or CRC.          |
+----------------------+----------------------+----------------------+
| `<i>`{=html}DAT-info | `<config_pat         | This SQLite 3        |
| d                    | h>/mame-dat-info.db` | database is used to  |
| atabase`</i>`{=html} |                      | provide a combined   |
|                      |                      | data store for all   |
|                      |                      | supported dat-info   |
|                      |                      | sources (emu-info,   |
|                      |                      | machine-info and     |
|                      |                      | software-info). The  |
|                      |                      | DAT-info sources are |
|                      |                      | re-imported (into    |
|                      |                      | the database)        |
|                      |                      | automatically during |
|                      |                      | reload whenever a    |
|                      |                      | DAT-info source      |
|                      |                      | file\'s modification |
|                      |                      | date changes or a    |
|                      |                      | different source     |
|                      |                      | file is used (you    |
|                      |                      | can also manually    |
|                      |                      | reimport each source |
|                      |                      | individually in the  |
|                      |                      | [configurati         |
|                      |                      | on](#Files_and_direc |
|                      |                      | tories "wikilink")). |
|                      |                      | Otherwise the data   |
|                      |                      | is directly fetched  |
|                      |                      | from the database.   |
|                      |                      | QMC2 Arcade supports |
|                      |                      | this database as     |
|                      |                      | well and also        |
|                      |                      | updates it when      |
|                      |                      | required.            |
+----------------------+----------------------+----------------------+

Regarding the actual value of `<config_path>` please refer to [this
section](#Configuration_path "wikilink"). The value of `<variant>` is
either *qmc2-sdlmame* (Linux / UNIX / Mac OS X) or *qmc2-mame*
(Windows).

## Key sequences / short cuts {#key_sequences_short_cuts}

Several functions (or *actions* in Qt jargon) can be accessed via key
sequence short cuts. The following table lists all of them together with
their default key-sequence mappings:

+-------------------------+-------------------------------------------+
| Key sequence (default)\ | Description\                              |
| \-\-\--                 | \-\-\--                                   |
+:========================+:==========================================+
| `Ctrl+P`                | Play the currently selected machine       |
|                         | (start emulation)                         |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+P`          | Linux/Unix and Windows only: Play the     |
|                         | currently selected machine (start         |
|                         | emulation) in embedded mode               |
+-------------------------+-------------------------------------------+
| `Ctrl+R`                | Reload the entire machine list            |
+-------------------------+-------------------------------------------+
| `Ctrl+J`                | Copy the currently selected machine to    |
|                         | the list of favorites                     |
+-------------------------+-------------------------------------------+
| `Ctrl+X`                | Linux/Unix and Windows only: Stop any     |
|                         | active processing, otherwise exit QMC2    |
+-------------------------+-------------------------------------------+
| `Ctrl+O`                | Linux/Unix and Windows only: Open the     |
|                         | options/preferences dialog                |
+-------------------------+-------------------------------------------+
| `Ctrl+I`                | Housekeeping: Clear the image cache       |
+-------------------------+-------------------------------------------+
| `Ctrl+M`                | Housekeeping: Clear the ProjectMESS cache |
|                         | (in-memory and/or on-disk)                |
+-------------------------+-------------------------------------------+
| `Ctrl+N`                | Housekeeping: Clear the icon cache        |
+-------------------------+-------------------------------------------+
| `Ctrl+T`                | Housekeeping: Recreate the template       |
|                         | configuration map (required if the XML    |
|                         | options template are changed at run-time) |
+-------------------------+-------------------------------------------+
| `Ctrl+,`                | Mac OS X only: Open the                   |
|                         | options/preferences dialog                |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+C`          | Housekeeping: Check the loaded template   |
|                         | configuration map against the currently   |
|                         | selected emulator\'s configuration        |
|                         | options and their defaults                |
+-------------------------+-------------------------------------------+
| `Ctrl+H`                | QMC2 documentation browser                |
+-------------------------+-------------------------------------------+
| `Ctrl+B`                | About QMC2: Version, license, system info |
|                         | etc.                                      |
+-------------------------+-------------------------------------------+
| `Ctrl+Q`                | Linux/Unix and Windows: About Qt          |
|                         | (version, license etc.)\                  |
|                         | Mac OS X: Stop any active processing,     |
|                         | otherwise exit QMC2                       |
+-------------------------+-------------------------------------------+
| `Ctrl+S`                | Check the current machine\'s ROM state    |
|                         | individually and update its state in the  |
|                         | ROM state cache                           |
+-------------------------+-------------------------------------------+
| `Ctrl+D`                | Analyse (deep-scan) the current           |
|                         | machine\'s ROM with the ROMAlyzer         |
+-------------------------+-------------------------------------------+
| `Ctrl+Z`                | Open the ROMAlyzer (system mode) to       |
|                         | deeply analyze the ROMs of one or more    |
|                         | system-sets                               |
+-------------------------+-------------------------------------------+
| `Ctrl+W`                | Open the ROMAlyzer (software mode) to     |
|                         | deeply analyze the ROMs of one or more    |
|                         | software-sets                             |
+-------------------------+-------------------------------------------+
| `Ctrl+E`                | Export the current ROM status to file     |
+-------------------------+-------------------------------------------+
| `Ctrl+1`                | Check the ROM states of all machines and  |
|                         | recreate the ROM state cache from scratch |
+-------------------------+-------------------------------------------+
| `Ctrl+2`                | Check image and icon files for existence  |
|                         | / accessibility / usability /             |
|                         | obsoleteness                              |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+C`            | Toggle ROM state filtering for status     |
|                         | ***C**orrect*                             |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+M`            | Toggle ROM state filtering for status     |
|                         | ***M**ostly correct*                      |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+I`            | Toggle ROM state filtering for status     |
|                         | ***I**ncorrect*                           |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+N`            | Toggle ROM state filtering for status     |
|                         | ***N**ot found*                           |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+U`            | Toggle ROM state filtering for status     |
|                         | ***U**nknown*                             |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+A`          | Setup QMC2 Arcade                         |
+-------------------------+-------------------------------------------+
| `Alt+PgUp`              | Increase the current machine\'s rank      |
+-------------------------+-------------------------------------------+
| `Alt+PgDown`            | Decrease the current machine\'s rank      |
+-------------------------+-------------------------------------------+
| `F2`                    | Rebuild the current machine\'s ROM set    |
|                         | with the ROMAlyzer                        |
+-------------------------+-------------------------------------------+
| `F5`                    | View machine list with full detail        |
+-------------------------+-------------------------------------------+
| `F6`                    | View parent/clone hierarchy               |
+-------------------------+-------------------------------------------+
| `F7`                    | View machines by category (only available |
|                         | when the use of catver.ini and/or         |
|                         | category.ini has been enabled)            |
+-------------------------+-------------------------------------------+
| `F8`                    | View machines by version they were added  |
|                         | to the emulator (only available when the  |
|                         | use of catver.ini has been enabled)       |
+-------------------------+-------------------------------------------+
| `F9`                    | ***WIP***: Switch to the currently active |
|                         | *attached* filtered machine list view     |
|                         | (aka *custom view*), or open the first    |
|                         | attached custom view if none is active    |
|                         | (does nothing if there are no attached    |
|                         | custom views)                             |
+-------------------------+-------------------------------------------+
| `F10`                   | Check software-states (only available     |
|                         | when the software-list detail is active)  |
+-------------------------+-------------------------------------------+
| `F11`                   | Toggle between full screen and windowed   |
|                         | mode                                      |
+-------------------------+-------------------------------------------+
| `F12`                   | Launch QMC2 Arcade                        |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+F2`         | Rebuild the ROM sets of all tagged        |
|                         | machines with the ROMAlyzer               |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+T`          | Tag the current machine                   |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+U`          | Untag the current machine                 |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+G`          | Toggle the tag mark of the current        |
|                         | machine                                   |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+L`          | Tag all machines                          |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+N`          | Untag all machines                        |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+I`          | Invert all tags                           |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+S`          | Check the ROM states of all tagged        |
|                         | machines                                  |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+D`          | Analyze (run the ROMAlyzer on) all tagged |
|                         | machines                                  |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+J`          | Add all tagged machines to the favorites  |
|                         | list                                      |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+X`          | Tag all visible machines (according to    |
|                         | the current ROM state filter)             |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+Y`          | Untag all visible machines (according to  |
|                         | the current ROM state filter)             |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+Z`          | Invert all tags of visible machines       |
|                         | (according to the current ROM state       |
|                         | filter)                                   |
+-------------------------+-------------------------------------------+
| `Shift+Down`            | Toggle tag mark of the current machine    |
|                         | and move the cursor one item down         |
+-------------------------+-------------------------------------------+
| `Shift+Up`              | Toggle tag mark of the current machine    |
|                         | and move the cursor one item up           |
+-------------------------+-------------------------------------------+
| `Shift+F5`              | Software-list view-mode *flat* (only      |
|                         | available when the software-list detail   |
|                         | is active)                                |
+-------------------------+-------------------------------------------+
| `Shift+F6`              | Software-list view-mode *tree* (only      |
|                         | available when the software-list detail   |
|                         | is active)                                |
+-------------------------+-------------------------------------------+
| `Shift+F9`              | Run the external ROM tool on the          |
|                         | currently selected machine                |
+-------------------------+-------------------------------------------+
| `Ctrl+Shift+F9`         | Run the external ROM tool on all tagged   |
|                         | machines                                  |
+-------------------------+-------------------------------------------+

When *Phonon* (Qt 4) or *Multimedia* (Qt 5) features are enabled, the
following short cuts will also be available:

+-------------------------+-------------------------------------------+
| Key sequence (default)\ | Description\                              |
| \-\-\--                 | \-\-\--                                   |
+:========================+:==========================================+
| `Ctrl+Alt+P`            | Audio player: Play / resume the current   |
|                         | track                                     |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+#`            | Audio player: Pause the current track     |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+S`            | Audio player: Stop playback               |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+Left`         | Audio player: Jump to the start of the    |
|                         | previous track                            |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+Right`        | Audio player: Jump to the start of the    |
|                         | next track                                |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+F`            | Audio player: Fast forward within the     |
|                         | current track (jump to the next track if  |
|                         | the end is reached)                       |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+B`            | Audio player: Fast backward within the    |
|                         | current track (jump to the previous track |
|                         | if the start is reached)                  |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+PgUp`         | Audio player: Raise volume                |
+-------------------------+-------------------------------------------+
| `Ctrl+Alt+PgDown`       | Audio player: Lower volume                |
+-------------------------+-------------------------------------------+
| `Ctrl+Y`                | Clear the YouTube (on-disk) image cache   |
+-------------------------+-------------------------------------------+

Key sequences marked ***Reserved***aren\'t available yet but planned to
be used in the future. Sequences marked***WIP*** are available when QMC2
has been built with `WIP=1` on the make command line.

## Building and installing QMC2 from source {#building_and_installing_qmc2_from_source}

### Preparations and notes {#preparations_and_notes}

Get and extract the QMC2 source code from the [download
page](http://qmc2.batcom-it.net/index.php/download/#sources) to a local
directory.

Note that the following sections assume you\'re using the newest code
from SVN. Our recommendations with regard to this are:

-   On Linux / UNIX and Mac OS X you should be using the de-facto
    standard `svn` command (in case you haven\'t installed it yet, the
    package is most likely named `<i>`{=html}subversion`</i>`{=html}).

```{=html}
<!-- -->
```
-   On Windows we recommend using
    [TortoiseSVN](http://tortoisesvn.net/).

We also assume that all other requirements are met (i. e. that the right
Qt, Xlib, SDL, \..., whatever libraries / headers are installed). [This
FAQ](QMC2_FAQ#Build_and_installation_instructions_for_specific_distributions "wikilink")
lists a few examples of what packages have to be installed on which
platform or distribution.

### Linux / UNIX {#linux_unix}

1\. Install the required packages (including their dependencies)

It\'s a hard job to collect the names of required packages on all of the
potential Linux / UNIX distributions out there, so we will not even
`<i>`{=html}try`</i>`{=html} to do that (but we\'re still interested to
hear from you if you have anything to share, of course!). Examples for
some popular Linux distributions (Debian, Ubuntu, openSUSE, Fedora and
Arch Linux) are included in [`<b>`{=html}this FAQ
section`</b>`{=html}](QMC2_FAQ#Build_and_installation_instructions_for_specific_distributions "wikilink"),
though.

What we basically need is this:

-   GNU make (`<i>`{=html}gmake`</i>`{=html})
-   Any C/C++ compiler that Qt supports on the target OS / platform
    (typically `<i>`{=html}gcc`</i>`{=html} /
    `<i>`{=html}g++`</i>`{=html})
-   Qt 4.8+ / Qt 5.1+ development packages or (better yet) a
    self-compiled Qt 4.8+ / Qt 5.1+ installation
    -   Qt 5.0.x is `<b>`{=html}not officially supported`</b>`{=html},
        however, it `<i>`{=html}may`</i>`{=html} work as well
    -   Qt 4.8.7 is `<b>`{=html}recommended`</b>`{=html}
-   Any SVN client (`<i>`{=html}subversion`</i>`{=html} recommended)
-   X11 development packages
-   SDL 1.2.x or SDL 2.x.x development packages (2.x.x recommended)

2\. Check out the source code from SVN

`$ mkdir ~/src; cd ~/src`\
`$ svn co https://svn.code.sf.net/p/qmc2/code/trunk qmc2`\
`$ cd qmc2`

or update the source code to the latest SVN revision

`$ cd ~/src/qmc2`\
`$ svn update`

(or unpack a tar-ball)

3\. Build and install QMC2 with distribution-specific configuration
turned on

`$ make DISTCFG=1`\
`$ su`\
`Password:`\
`# make install DISTCFG=1`\
`# logout`

If no distribution-specific configuration is available, you\'ll see a
warning that some `.cfg` file is missing and it will try a fall back to
the default configuration for the given OS & platform\... if that fails,
try `DISTCFG=0` (which is the default so you can also just omit it). If
this fails as well, please [contact
us](About_QMC2#Contact_and_contributions "wikilink") for support! It
will probably help us if you\'d include the output from `make os-detect`
in this case:

`$ make os-detect`\
`Operating System ............ Linux`\
`Distribution / OS version ... openSUSE_Tumbleweed`\
`System information .......... Linux marvin 4.9.3-1-default #1 SMP PREEMPT Thu Jan 12 11:32:53 UTC 2017 (2c7dfab) x86_64 x86_64 x86_64 GNU/Linux`\
`System cfg-file (ok) ........ arch/Linux.cfg`\
`Distribution cfg-file (ok) .. arch/Linux/openSUSE_Tumbleweed.cfg`

4\. Clean up the source tree

`$ make distclean DISTCFG=1`

5\. Optionally build & install `<i>`{=html}QMC2 Arcade`</i>`{=html}:

`$ make arcade DISTCFG=1`\
`$ su`\
`Password:`\
`# make arcade-install DISTCFG=1`\
`# logout`\
`$ make distclean DISTCFG=1`

6\. Optionally build & install [`<i>`{=html}Qt CHDMAN
GUI`</i>`{=html}](Qt_CHDMAN_GUI "wikilink"):

`$ make qchdman DISTCFG=1`\
`$ su`\
`Password:`\
`# make qchdman-install DISTCFG=1`\
`# logout`\
`$ make distclean DISTCFG=1`

7\. Optionally convert & install the man-pages:

`$ make man`\
`$ sudo make man-install`

### Mac OS X {#mac_os_x}

Please follow the steps in [**this FAQ**](QMC2_FAQ#Mac_OS_X "wikilink")
to build and install QMC2 from source on Mac OS X 10.6 (*Snow Leopard*),
10.7 (*Lion*), 10.8 (*Mountain Lion*), 10.9 (*Mavericks*), 10.10
(*Yosemite*), 10.11 (*El Capitan*) or 10.12 (*macOS Sierra*)!

### Windows

#### Building QMC2 with MinGW (GCC) {#building_qmc2_with_mingw_gcc}

-   Prerequisites:
    -   Get, install and setup the new MSYS2 based `<i>`{=html}[MAME
        dev-tools](http://mamedev.org/tools/)`</i>`{=html} for your
        platform (32- and/or 64-bit). Keep it up to date!
    -   Open `win32env.bat` from the MSYS2 installation folder.
    -   Install the SDL 2 and Qt 4 development packages as well as
        *subversion* (SVN):
        `pacman -S mingw-w64-x86_64-SDL2 mingw-w64-x86_64-qt4 subversion`
        -   Note 1: Somehow MSYS2 doesn\'t allow the installation of Qt
            4 and Qt 5 in parallel (although that\'s no problem at all,
            basically), so you would need separate build environments
            for MAME (Qt 5) and QMC2 (Qt 4)!
        -   Note 2: You *can* use Qt 5 to build QMC2 on Windows
            (starting with QMC2 SVN r8100), but as we are not completely
            ready for Qt 5 yet you\'re more or less on your own if you
            do. In this case replace the above command with the
            following:
            -   `pacman -S mingw-w64-x86_64-SDL2 mingw-w64-x86_64-qt5 mingw-w64-x86_64-qtwebkit subversion`
        -   **Note 3: Qt 5\'s `qmake` command on Windows produces wrong
            paths in the make-files it generates when `sh.exe` is found
            in some path which is part of the PATH environment
            variable - see
            [QTBUG-48876](https://bugreports.qt.io/browse/QTBUG-48876) -
            so you have to rename or remove that file
            (`<mingw-folder>/usr/bin/sh.exe`) before you go on:**
            -   `mv /usr/bin/sh /usr/bin/sh.save`
        -   Note 4: When you were using Qt 4 before and now work with Qt
            5, you will not be able to go back unless you have a backup
            of QMC2\'s [configuration
            path](#Configuration_path "wikilink"), or `qmc2.ini` in
            particular! The settings file format changes seamlessly when
            switching to Qt 5 and that new format is incompatible with
            Qt 4.
    -   Change the current working directory to the folder where you
        extracted the QMC2 source code or where you keep your local SVN
        working copy.
-   Main GUI:
    -   Run `make` or `make -j<#CPUs + 1>` to build the main GUI\'s
        binary.
    -   After compilation is complete, you\'ll find the resulting binary
        (`qmc2-mame.exe`) in the `release/` folder.
    -   Execute `release/qmc2-mame.exe` to run the main GUI.
-   QMC2 Arcade (optional):
    -   Run `make arcade` or `make -j<#CPUs + 1> arcade` to build the
        QMC2 Arcade binary.
    -   After compilation is complete, you\'ll find the resulting binary
        (`qmc2-arcade.exe`) in the `arcade/release/` folder.
    -   Execute `arcade/release/qmc2-arcade.exe` to run QMC2 Arcade.
-   Qt CHDMAN GUI (optional):
    -   Run `make qchdman` or `make -j<#CPUs + 1>` to build the Qt
        CHDMAN GUI binary.
    -   After compilation is complete, you\'ll find the resulting binary
        (`qchdman.exe`) in the `tools/qchdman/release/` folder.
    -   Execute `tools/qchdman/release/qchdman.exe` to run Qt CHDMAN
        GUI.
-   Cleaning up the source tree:
    -   `make distclean`

#### Building QMC2 with Visual C++ 2010 {#building_qmc2_with_visual_c_2010}

-   For correct embedding of static images that QMC2 uses (mostly icons)
    it\'s necessary to manually copy all image files from
    `data\img\classic\` to `data\img\`, overwriting the existing
    symbolic links.
-   If you\'d like to exchange some images with those in other image
    sets (see sub-directories below `data\img\`, i. e. `crazy\` or
    `cubes\`), just copy these files over the ones that are in
    `data\img\` now.
-   Edit the batch script `scripts\generate-vcprojects.bat` and adjust
    the path variables at the beginning of the script. Note that the
    script requires [sed for
    Windows](http://gnuwin32.sourceforge.net/packages/sed.htm) (and
    optionally [TortoiseSVN](http://tortoisesvn.net/) when using code
    from the SVN repository).
    -   Make sure to install the development package of SDL 2 to some
        place - see
        [<http://libsdl.org/download-2.0.php>](http://libsdl.org/download-2.0.php)
        for the latest version.
    -   The script configures the build to enable support for
        [libarchive](http://www.libarchive.org/) - preparing this
        requirement on your development system isn\'t covered here;
        follow the [official build instructions for
        libarchive](https://github.com/libarchive/libarchive/wiki/BuildInstructions#WindowsVisual_Studio)
        to create the library on Windows.
-   When you\'re building for 64-bit, remove any existing project and
    solution files related to it, otherwise you\'ll get *broken
    projects* in Visual Studio later:
    `del *-x64.* && del arcade\*-x64.* && del tools\qchdman\*-x64.*`.
-   Open a command prompt window (`cmd.exe`) and change the current
    working directory to the path where you extracted the QMC2 source
    code (or where you keep your local SVN working copy) and run
    `scripts\generate-vcprojects.bat`. This will create additional
    sub-directories (`debug\` and `release\`) for each project and
    generate 6 VC++ project files: `qmc2-mame[-x64].vcxproj`,
    `arcade\qmc2-arcade[-x64].vcxproj` and
    `tools\qchdman\qchdman[-x64].vcxproj`.
-   Open / add the generated project files in Visual C++ 2010. Only add
    projects for the same target platform to the same solution: x86
    (*qmc2-mame*, *qmc2-arcade*, *qchdman*) vs. x64 (*qmc2-mame-x64*,
    *qmc2-arcade-x64*, *qchdman-x64*).
-   Only for 64-bit builds you have to adjust a few more things:
    -   Change the target platform of all projects to x64! To do this,
        open the solution\'s context menu, click *Configuration Manager*
        and open the *Active solution platform* drop-down menu. Click
        the *New* item, then select *x64* from the platform drop-down
        (or enter it manually), keep *Win32* as the value for *Copy
        settings from* and click the *OK* button, then *Close* the
        configuration manager which should show the value *x64* for all
        projects in the *Platform* column now.
    -   Select *Windows7.1SDK* instead of *v100* as *Platform Toolset*
        for all projects. To do so, open a project\'s context menu and
        click *Properties*. Then go to *Configuration Properties* -\>
        *General* -\> *Platform Toolset* and select *Windows7.1SDK* from
        the drop-down menu.
-   Select *Build* from each project\'s context menu to create the
    binary (`qmc2-mame.exe`, `qmc2-arcade.exe` or `qchdman.exe`).
-   After compilation is complete, you\'ll find the resulting binary in
    the respective `release\` folder (`release\`, `arcade\release\` or
    `tools\qchdman\release\`).
-   Select *Clean* from each project\'s context menu before attempting a
    new build!

#### Installation on Windows {#installation_on_windows}

Provided that all necessary DLLs are included in paths pointed to by the
`PATH` environment variable, an installation isn\'t really required on
Windows. As on Linux/UNIX and Mac OS X, you can simply start the
executables from the build directory.

If you would like to create binary packages, all you\'d have to do is
copy the relevant files (binaries/DLLs and data) into a directory which
you package as an archive afterwards (using zip or rar, for example).
The installation at a user\'s end would then just be to extract this
archive. That\'s it! There\'s nothing like a script to support you in
that, though.

Besides the VC runtime DLLs (if built with MSVC), the required DLLs
include:

`imageformats\*.dll`\
`imports\* (recursively, only *.dll and qmldir files)`\
`phonon_backend\phonon_ds94.dll`\
`phonon4.dll`\
`QtCore4.dll`\
`QtDeclarative4.dll`\
`QtGui4.dll`\
`QtNetwork4.dll`\
`QtOpenGL4.dll`\
`QtScript4.dll`\
`QtScriptTools4.dll`\
`QtSql4.dll`\
`QtSvg4.dll`\
`QtTest4.dll`\
`QtWebKit4.dll`\
`QtXml4.dll`\
`QtXmlPatterns4.dll`\
`sqldrivers\qsqlite4.dll`\
`SDL2.dll`

MinGW builds additionally need these DLLs (get them from your MSYS2
MinGW installation):

`libgcc_s_seh-1.dll`\
`libstdc++-6.dll`\
`libwinpthread-1.dll`

## Code changes relevant for this document {#code_changes_relevant_for_this_document}

+----------+------------------+-----------------+------------------+
| Version\ | Category\        | Type\           | Description\     |
| \-\-\--  | \-\-\--          | \-\-\--         | \-\-\--          |
+:=========+:=================+:================+:=================+
| 0.196    | Sample checker   | Removed feature | The sample       |
|          |                  |                 | checker has been |
|          |                  |                 | removed because  |
|          |                  |                 | it didn\'t work  |
|          |                  |                 | correctly /      |
|          |                  |                 | MAME\'s a        |
|          |                  |                 | mystery when it  |
|          |                  |                 | comes to samples |
|          |                  |                 | ;).              |
+----------+------------------+-----------------+------------------+
| 0.195    | Device           | Improvement     | Removed the use  |
|          | configurator     |                 | of a *slot-info  |
|          |                  |                 | cache* and all   |
|          |                  |                 | related UI hooks |
+----------+------------------+-----------------+------------------+
|          | Emulator setup   | New feature     | Added an         |
|          |                  |                 | *enforce         |
|          |                  |                 | default* toggle  |
|          |                  |                 | switch to every  |
|          |                  |                 | option\'s action |
|          |                  |                 | items to allow   |
|          |                  |                 | for passing      |
|          |                  |                 | default values   |
|          |                  |                 | to the emulator  |
+----------+------------------+-----------------+------------------+
| 0.192    | General          | New feature     | Added a new      |
|          |                  |                 | [*setup          |
|          |                  |                 | wizard           |
|          |                  |                 | *](#Starting_QMC |
|          |                  |                 | 2_for_the_first_ |
|          |                  |                 | time "wikilink") |
+----------+------------------+-----------------+------------------+
|          | Notes templates  | Renamed macro   | Renamed the      |
|          |                  |                 | former           |
|          |                  |                 | *                |
|          |                  |                 | \$GHOST_VIDEO\$* |
|          |                  |                 | [system-notes    |
|          |                  |                 | template         |
|          |                  |                 | macro](#System-n |
|          |                  |                 | otes_template_ma |
|          |                  |                 | cros "wikilink") |
|          |                  |                 | to               |
|          |                  |                 | *\$VI            |
|          |                  |                 | DEO_THUMBNAIL\$* |
+----------+------------------+-----------------+------------------+
|          | Notes templates  | New feature     | Added a          |
|          |                  |                 | JS-accessible    |
|          |                  |                 | function to      |
|          |                  |                 | determine the    |
|          |                  |                 | current          |
|          |                  |                 | operating system |
|          |                  |                 | (see             |
|          |                  |                 | [here](#Misc     |
|          |                  |                 | ellaneous_functi |
|          |                  |                 | ons "wikilink")) |
+----------+------------------+-----------------+------------------+
| 0.187    | QMC2 Arcade      | New feature     | Added the new    |
|          |                  |                 | CLI option       |
|          |                  |                 | `-debugqt` to    |
|          |                  |                 | QMC2 Arcade      |
+----------+------------------+-----------------+------------------+
| 0.186    | Notes templates  | New feature     | Added            |
|          |                  |                 | JS-accessible    |
|          |                  |                 | functions to     |
|          |                  |                 | open PDF manuals |
|          |                  |                 | from system- and |
|          |                  |                 | software-notes   |
|          |                  |                 | templates (see   |
|          |                  |                 | [here](#PDF_manu |
|          |                  |                 | als "wikilink")) |
+----------+------------------+-----------------+------------------+
|          | ROMAlyzer        | Renamed feature | The former       |
|          |                  |                 | *Report* tab has |
|          |                  |                 | been renamed to  |
|          |                  |                 | *Analyzer* and   |
|          |                  |                 | related widgets  |
|          |                  |                 | have been moved  |
|          |                  |                 | to it            |
+----------+------------------+-----------------+------------------+
| 0.183    | Software lists   | New feature     | Added support    |
|          |                  |                 | for saving and   |
|          |                  |                 | restoring the    |
|          |                  |                 | last selected    |
|          |                  |                 | software item    |
|          |                  |                 | (per system)     |
+----------+------------------+-----------------+------------------+
|          | General          | New feature     | Added support    |
|          |                  |                 | for system- and  |
|          |                  |                 | software-manuals |
+----------+------------------+-----------------+------------------+
| 0.70     | General          | New feature     | Added an *icon   |
|          |                  |                 | cache database*  |
|          |                  |                 | which stores     |
|          |                  |                 | decompressed     |
|          |                  |                 | icon data        |
|          |                  |                 | already mapped   |
|          |                  |                 | to machine IDs   |
|          |                  |                 | in order to      |
|          |                  |                 | speed up the     |
|          |                  |                 | process of       |
|          |                  |                 | loading them     |
+----------+------------------+-----------------+------------------+
|          | Software lists   | New feature     | Added optional   |
|          |                  |                 | automatic        |
|          |                  |                 | state-name       |
|          |                  |                 | adjustment       |
+----------+------------------+-----------------+------------------+
| 0.69     | ROMAlyzer        | Renamed feature | The former       |
|          |                  |                 | *check-sum       |
|          |                  |                 | wizard* has been |
|          |                  |                 | renamed to       |
|          |                  |                 | [*check-sum      |
|          |                  |                 | finder           |
|          |                  |                 | *](#Check-sum_fi |
|          |                  |                 | nder "wikilink") |
|          |                  |                 | and its          |
|          |                  |                 | auto-repair      |
|          |                  |                 | functionality    |
|          |                  |                 | has been removed |
+----------+------------------+-----------------+------------------+
| 0.66     | General          | New feature     | Added a *machine |
|          |                  |                 | list database*   |
|          |                  |                 | for custom views |
|          |                  |                 | (future)         |
+----------+------------------+-----------------+------------------+
| 0.65     | ROMAlyzer        | New feature     | Added support    |
|          |                  |                 | for CHD handling |
|          |                  |                 | to the           |
|          |                  |                 | collection       |
|          |                  |                 | rebuilder        |
+----------+------------------+-----------------+------------------+
|          | General          | New feature     | Added skipping   |
|          |                  |                 | of emulator      |
|          |                  |                 | identification   |
|          |                  |                 | during start-up  |
|          |                  |                 | when the         |
|          |                  |                 | modification     |
|          |                  |                 | time of the      |
|          |                  |                 | binary hasn\'t   |
|          |                  |                 | changed          |
+----------+------------------+-----------------+------------------+
|          | General          | New feature     | Added a          |
|          |                  |                 | *catver.ini      |
|          |                  |                 | optimizer* tool  |
+----------+------------------+-----------------+------------------+
| 0.59     | General          | New feature     | Added optional   |
|          |                  |                 | support for      |
|          |                  |                 | *libarchive*     |
|          |                  |                 | (compile-time    |
|          |                  |                 | option           |
|          |                  |                 | `LIBARCHIVE`)    |
+----------+------------------+-----------------+------------------+
| 0.58     | General          | New feature     | Added freely     |
|          |                  |                 | definable        |
|          |                  |                 | *additional      |
|          |                  |                 | (custom)         |
|          |                  |                 | artwork* classes |
+----------+------------------+-----------------+------------------+
|          | General          | New feature     | Added            |
|          |                  |                 | *individual      |
|          |                  |                 | (parent)         |
|          |                  |                 | fallback         |
|          |                  |                 | settings* for    |
|          |                  |                 | built-in and     |
|          |                  |                 | custom artwork   |
|          |                  |                 | classes          |
+----------+------------------+-----------------+------------------+
| 0.57     | Notes templates  | Behavior change | If an XML query  |
|          |                  |                 | doesn\'t contain |
|          |                  |                 | `do              |
|          |                  |                 | c($xmlDocument)` |
|          |                  |                 | it\'s            |
|          |                  |                 | automatically    |
|          |                  |                 | prepended to the |
|          |                  |                 | query string     |
+----------+------------------+-----------------+------------------+
|          | General          | Improvement     | Added an option  |
|          |                  |                 | to               |
|          |                  |                 | enable/disable   |
|          |                  |                 | the loading      |
|          |                  |                 | animation        |
+----------+------------------+-----------------+------------------+
|          | ROMAlyzer        | Improvement     | Added *hash      |
|          |                  |                 | cache* and *dry  |
|          |                  |                 | run mode* to the |
|          |                  |                 | collection       |
|          |                  |                 | rebuilder        |
+----------+------------------+-----------------+------------------+
| 0.56     | ROMAlyzer        | New feature     | Added *hash      |
|          |                  |                 | cache* to the    |
|          |                  |                 | check-sum        |
|          |                  |                 | scanner          |
+----------+------------------+-----------------+------------------+
| 0.54     | General          | New feature     | Added support    |
|          |                  |                 | for video snaps  |
+----------+------------------+-----------------+------------------+
| 0.53     | CLI              | New feature     | Added            |
|          |                  |                 | *reconfigure*    |
|          |                  |                 | (`-r`) command   |
|          |                  |                 | line option      |
+----------+------------------+-----------------+------------------+
|          | General          | Behavior change | QMC2 continues   |
|          |                  |                 | loading even if  |
|          |                  |                 | the emulator     |
|          |                  |                 | binary cannot be |
|          |                  |                 | identified as    |
|          |                  |                 | MAME             |
+----------+------------------+-----------------+------------------+

[Category:WikiPages](Category:WikiPages "wikilink")
