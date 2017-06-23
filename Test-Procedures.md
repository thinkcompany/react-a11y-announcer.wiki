Perform the steps below to test the React Announcer...

Desktop screen reader:
* With screen reader turned on, navigate to URL (localhost:3000)
* Ensure virtual cursor position at top of page (In Windows NVDA/JAWS, press CTRL+Home)
* Arrow down until hearing "Trigger new announcement" button
* Press ENTER key
* You should hear, "Here's a new announcement!" through the screen reader when the text appears visually

Repeat steps but change ENTER key step to SPACE key, both should work.

Mobile screen reader (VO, TalkBack):
* With screen reader turned on, navigate to URL (localhost:3000)
* Quickly swipe right until "Trigger new announcement" button is in focus and announced to screen reader
* Double tap to activate button
* You should hear, "Here's a new announcement!" through screen reader when the text appears visually
