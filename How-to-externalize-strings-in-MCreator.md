This page explains how to externalize strings in MCreator so they can be translated using translation files.

Help translating here: https://github.com/MCreator/MCreator/issues/15

## Externalizing simple strings

To externalize simple strings, do as in this example.

Change

`private final JCheckBox isGas = new JCheckBox("Check if this fluid is gas");`

to

`private final JCheckBox isGas = new JCheckBox(L10N.t("elementgui.fluid.isgas"));`

and add entry to `./plugins/mcreator-localization/lang/texts.properties`

`elementgui.fluid.isgas=Check if this fluid is gas`

When adding new translation keys, try to follow the existing naming scheme as much as possible.

## Externalizing strings with variables

To externalize string with variable, do as in this example.

Change

`return "No description for entry " + getReadableName() + " found";`

to

`return L10N.t("datalists.nodescription", getReadableName());`

and add entry to `./plugins/mcreator-localization/lang/texts.properties`

`datalists.nodescription=No description for entry {0} found`

When adding new translation keys, try to follow the existing naming scheme as much as possible.

## texts.properties syntax

texts.properties file is a standard Java translation file. Check existing entries for format example.