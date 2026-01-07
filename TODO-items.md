Here's a list of TODO items I'd like to get sorted out in amiwm and submitted up to Marcus for inclusion!

 * Implement the rest of full-screen support; make sure full-screen for firefox, chromium, vlc work and document the differences
 * Choose a X11 API to implement multi-head desktop support, implement an MVP
 * Extend Keyboard to add a new Keyboard intercept to allow for OS specific extensions - I've implemented "AvControl" locally to implement FreeBSD specific calls to brightness, volume control, etc, but due to how keyboard interception/handoff works amiwm only technically supports a single keyboard intercept module
