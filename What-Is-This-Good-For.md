# What is this good for?

REeXG is the member of the REeX family for graphical interfaces, such as NUTControl's tray icon and window. It takes Qt as the template, without using Qt.

GS-ModelBench, a benchmark for local AI models, needs REeXG for its window, to:
- show pages and move between them;
- show large tables that can be sorted, filtered, edited and copied;
- take input in forms: text fields, choices, switches and sliders;
- draw charts: bars, lines, scatter plots with error bars and heat maps, where a click on a point or cell opens what lies behind it;
- show progress bars that update while a run goes on;
- talk to ModelBench's REeX+ service: send requests and receive the updates it pushes;
- follow light and dark themes, work fully from the keyboard with visible focus, and keep text ready for translation.

NUTControl, which looks after the UPS connected to this PC, needs REeXG for its desktop part, to:
- show a tray icon in the panel that shows the battery charge and whether the UPS is on mains power or on battery, with a menu;
- show desktop notifications;
- show a window with pages and move between them;
- take input: number fields, a choice, switches and buttons, and disable what cannot be chosen;
- ask for confirmation before an action;
- ask for a login;
- show a list, newest first;
- start at login, and save each user's own preferences;
- talk to NUTControl's REeX+ service: send requests and receive the updates it pushes.
