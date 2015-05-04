# RedDeer Spy view

## About Spy view
RedDeer Spy view provides tracking of widgets inside an Eclipse application. In opposite to SWTBot Spy view, RedDeer spy view provides more meaningful and clean way to track widgets and their information.
[[img/reddeer_spy_view.png]]

## How to use
Widget tracking is turned on by pressing CTRL + ALT key combination. To let information about a widget be shown regardless cursor location, press CTRL + ALT key combination again while cursor is over the widget. This stops widget tracking and in RedDeer Spy view is shown information about last inspected widget.

## Widget information
RedDeer Spy view provides basic information about widgets such as their classes. In case of existence of RedDeer widget implementation for a Eclipse widget there is shown possible RedDeer widget implementation class. Eclipse widgets having some text provide also information about such text. Further information about widget contains its siblings and children. Finally, there is a widget tree containing all parents of a widget to the root (Workbench Shell), as well as children and siblings of this widget.
[[img/spy_view_tracking.png]]