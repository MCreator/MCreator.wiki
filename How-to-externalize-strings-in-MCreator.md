This page explains how to externalize strings in MCreator so they can be translated using thranslation files.

## Externalizing simple strings

To externalize simple strings, do as in this example.

Change

`private final JCheckBox isGas = new JCheckBox("Check if this fluid is gas");`

to

`private final JCheckBox isGas = new JCheckBox(L10N.t("elementgui.fluid.isgas"));`

and add entry to `./plugins/mcreator-localization/lang/texts.properties`

`elementgui.fluid.isgas=Check if this fluid is gas`

When adding new translation keys, try to follow existing naming scheme as much as possible.

## Externalizing strings with variables

To externalize string with variable, do as in this example.

Change

`return "No description for entry " + getReadableName() + " found";`

to

`return L10N.t("datalists.nodescription", getReadableName());`

and add entry to `./plugins/mcreator-localization/lang/texts.properties`

`datalists.nodescription=No description for entry {0} found`

When adding new translation keys, try to follow existing naming scheme as much as possible.

## texts.properties syntax

texts.properties file is standard Java translation file. Check existing entries for format example.

## Adding new language

To add new language, add new file to `./plugins/mcreator-localization/lang/` with name such as
`texts_de_DE.properties` for German translation.

Do not copy existing texts from English, but add each one separately, to avoid having Enlglish translation
entries in different language file.