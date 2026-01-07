Here's a list of TODO items I'd like to get sorted out in amiwm and submitted up to Marcus for inclusion!

## Unsorted Big Items

 * (2026/01) Implement the rest of full-screen support; make sure full-screen for firefox, chromium, vlc work and document the differences
 * (2026/01) Choose a X11 API to implement multi-head desktop support, implement an MVP
 * (2026/01) Extend Keyboard to add a new Keyboard intercept to allow for OS specific extensions - I've implemented "AvControl" locally to implement FreeBSD specific calls to brightness, volume control, etc, but due to how keyboard interception/handoff works amiwm only technically supports a single keyboard intercept module
 * (2026/01) It would be nice to be able to implement graphical widgets to add to the menu bar? For example, a graphical x11 battery widget.


## Adrian's TODO / in progress list

 * (2022, earlier) - remove some of the global variables in amiwm, generally clean up the codebase somewhat
 * Extract the widget drawing code out into a library, so it can be reused for other amiwm programs
 * Add an MVP battery extension to show the battery/charge level as a text widget