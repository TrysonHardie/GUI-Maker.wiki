To Do:
* AutoIt language: GUICtrlSetOnEvent, GUICtrlSetCursor

Remove Disadvanteges:
* Elements represented by Pixmaps, so you can't see some changes: color, font etc.
* No binary files

# How to add new GUI element
You need to edit _langstartegy.cpp_, _mainwindow.cpp_; and create files in "_/data/img/GUIicons/_", "_/data/HelpSources/**yourlanguage**/_".

1. Create file "/data/HelpSources/__yourlanguage__/__name__.schelp", in which methods and arguments are described
2. Add Pixmap "__name__.png" to "/data/img/GUIicons/"
3. Add __name__ of new element to QStringList in `void MainWindow::loadImages()`: `QStringList fnames = {"Button", "ListView", "StaticText",...};`
4. Describe how to draw element in `void **yourlanguage**LangStrategy::paintElement(const TreeItem *t, QPainter *painter)`; and how to get source code of it in `QString **yourlanguage**LangStrategy::get_sourceCode(const TreeItem *treeItem, const bool &richText) const` (langstartegy.cpp).

# How to add new language
1. Create class named `__yourlanguage__LangStrategy`, derived from AbstractLangStrategy() in langstrategy.cpp
2. Type `friend class __yourlanguage__LangStrategy;` in treeitem.h
2. Type in the constructor of MainWindow- `m_AllLangStrategies.append(new __yourlanguage__LangStrategy());`
3. Add needed gui elements. If they have a common methods - create a CommonMethod.schelp-file in "_/data/HelpSources/**yourlanguage**/_".
