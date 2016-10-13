Welcome to the GUI-Maker wiki!
To Do:
Remove Disadvanteges:
* Elements represented by Pixmaps, so you can't see some changes: color, font etc.
* No binary files

# How to add new GUI element
You need to edit _langstartegy.cpp_, _treeitem.cpp_, _mainwindow.cpp_; and create files in "_/data/img/GUIicons/_", "_/data/HelpSources/**yourlanguage**/_".

1. Create file "/data/HelpSources/__yourlanguage__/__name__.schelp", in which methods and arguments are described
2. Add Pixmap "__name__.png" to "/data/img/GUIicons/"
3. Add __name__ of new element to QStringList in `void MainWindow::loadImages()`: `QStringList fnames = {"Button", "ListView", "StaticText",...};`
4. Describe how to draw element in `void **yourlanguage**LangStrategy::paintElement(const TreeItem *t, QPainter *painter)` (langstartegy.cpp); and how to get source code of it in `void TreeItem::get_info_**yourlanguage**(const bool &richText) const` (treeitem.cpp).
