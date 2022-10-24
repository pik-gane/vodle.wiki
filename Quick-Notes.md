This is just a collection of quick notes that might become Issues, Discussion items, etc.

# Fixes

- email remove period after title
- in app: back button does not work after opening imprint or privacy, privacy fonts missing, deep links not working
- dismiss dialogs on leaveview
- remove some pages from history: preview and draft when started, draft when using example
- translate FAQ, remove "rating" from it, remove padding on top of help page
- test link doesn't seem to open in firefox from android app
- fix cannot fetch resource issue
- add manifest: https://web.dev/native-hardware-fullscreen/
- remove landing-page from assets in apk! (maybe better move it somewhere else completely)
- tally when to be performant? if own change, use update_tally, else use tally_all: if same poll as open, frequently; if no poll open, less frequently; if other poll than open, least frequently.
- proper dismissal of news
- proper exception handling to avoid deadlocks
- sum of all ratings modulo large, blake hash, interpret as random number
- add line separators to "about"
- make email/password be nonresponsive when not editing
- make form fields focus correctly
- help -> faq -> align buttons at top of text
- settings: set focus on "edit", click "OK" on hitting "enter", align "edit" button vertically
- shorten db doc ids to speed up couchdb?
- put static poll data and static option data in one doc each
- in debug mode show tallying busy indicator distinguishing between update and all.
- move "delete my data" to bottom of settings page
- add referrer to twitter link to be able to see traffic
- in venn diagram, make labels of hidden options darker
- remove approve OF 
- default wap slider responsiveness
- faq: wap instead of rating
- fuzzy dots in front when not showing live results
- privacy footer in poll page
- remove delegate note from welcome msg. as long as not implemented
- remember live results toggle state
- invitation punctuation
- ended poll disappears
- improve venn diagram with many options (focus on overlap with first (and second) ranked?)
- find out why simultaneous joinpolls take so long (couchdb problem?)
- fix wrong empty section texts in mypolls
- "bisheriges passwort"
- "offen" -> laufend


# Improvements / Features

- walkthrough video
- assist page: randomize order and one option at a time mode
- notify of language change due to stored language setting after login
- when starting, check on vodle.it for important messages like data breach notifications
- app permissions and links
- hint for searching compromises
- show n_not_abstaining in mypolls?
- add "report an issue" to menu
- add "approval thresholds" as dashed lines, computed from simulating own r=0 or 100
- show "waiting" overlay if there is no internet connection but one is needed, otherwise show warning sign at the top right
- simple english, * footnote for missing translations
- best practises under help
- use vodle logo in running text?
- web app: tooltips?


## "Moderation" View

- show factions as pale squares labelled by favourite
- for a selected combination of factions, show which options receive how much >0 and how much approval
  - unused factions are in a bottombar, unused options in a sidebar. dragging.
  - used factions form a circle, possible compromised listed in descending no. of >0 in the middle. for selected option the potential is shown inside the faction boxes as smaller blue boxes, the approval as smaller green boxes, the vote as even smaller dark green boxes. when clicking into a box, it is rotated to the right and a zoom-in panel at the right border shows the sorted ratings, cutoff, approval bar, marks the approving ratings as either light or dark green, and names the vote-receiving option for each rating. during this, the left sidebar is closed.


## Integrations

- fediverse:
	- send msg and notifications to it
	- set up polls from it
- slack, mattermost?
- liquid feedback, pol.is?
- https://thedecider.app/



# Organizational / Legal

- trademark https://sfconservancy.org/projects/services/
- assess footprint: 
	- https://docs.green-coding.org/docs/prologue/introduction/ 
		- https://developer.chrome.com/docs/puppeteer/
			- https://developer.chrome.com/docs/devtools/recorder/
	- https://github.com/Boavizta/boagent


# Useful links

- notification icon https://stackoverflow.com/questions/53925894/ionic-what-is-the-correct-way-to-change-icon-in-local-notifications-plugin/54115579#54115579 or
```
led: ‘FF0000’,  
icon: ‘assets://icon/icon-notify’,
smallIcon: ‘assets://icon/icon-notify-small’
```
- deep links: https://ionicframework.com/docs/native/deeplinks https://capacitorjs.com/docs/guides/deep-links 
