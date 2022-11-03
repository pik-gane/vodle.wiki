This is just a collection of quick notes that might become Issues, Discussion items, Action items, etc.

# Fixes

- sometimes poll seems to have ended (incomplete syncing) even after logging out and in again
- Venn diagram w small shares not working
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
- make light pie slightly smaller to clarify that dark part is pie piece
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

### Delegation
- don't show exact no. of effective delegations, only direct incoming delegations and no. of effective no. up to 10, then >10.
- use max on cycle. if on cycle, activate slider and show a note below it (a triangle with a "!" ?), make knob dashed when smaller than max, in that case show max as solid disc like in acyclic delegation

### Intro poll-wide budget threshold and unit
- algo: 
	- if there is a threshold: sum up shares of all options below treshold. if still below threshold, add options bottom-to-top until threshold is met. use lottery between these options to assign the sum of shares to one of them.
	- then, if the budget splits into k equal units: put shares in a random order and position on a pie chart, then give each unit to the pie containing angle 2pi/k. 

## vodle button for website or browser

### technologies
- chrome extensions
- firefox plugins
- getting tables (similar for lists) in jquery: https://stackoverflow.com/questions/10434711/how-to-iterate-through-a-table-rows-and-get-the-cell-values-using-jquery/25171001

## Delegation

1. full delegation if no cycle / or with cycle (then take max wap on cycle?)
2. delegate rating of individual options
3. delegate conditionally:
 - limit path length
    - if directly violated, delegation fails
    - if new delegation violates constraints of dependents, warn that this will break earlier delegations
    - if break, break all violated at once
 - limit total weight?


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

## Workflow

- add Minna's comments to CONTRIBUTING.md and en.json
- add glossary in Crowdin's glossary tool: https://crowdin.com/project/vodle/resources/glossary

# Useful links

- notification icon https://stackoverflow.com/questions/53925894/ionic-what-is-the-correct-way-to-change-icon-in-local-notifications-plugin/54115579#54115579 or
```
led: ‘FF0000’,  
icon: ‘assets://icon/icon-notify’,
smallIcon: ‘assets://icon/icon-notify-small’
```
- deep links: https://ionicframework.com/docs/native/deeplinks https://capacitorjs.com/docs/guides/deep-links 
- identity vault: https://devdactic.com/ionic-identity-vault/
- page transitions, gestures: https://ionicframework.com/blog/building-interactive-ionic-apps-with-gestures-and-animations/
- performance: https://ionicframework.com/blog/5-tips-to-improve-ionic-angular-app-performance/  https://ionicframework.com/blog/guest-post-ionic-angular-performance-tuning/  https://developers.google.com/web/tools/lighthouse/#devtools
- AOT https://angular.io/guide/aot-compiler
- sponsor button: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/displaying-a-sponsor-button-in-your-repository#about-funding-files
- f-droid deployment: https://f-droid.org/en/contribute/
- badges in corners: https://forum.ionicframework.com/t/how-to-add-a-badge-to-a-icon-inside-a-ion-button/70868
- pubkey encrypt: https://www.npmjs.com/package/libsodium-wrappers https://doc.libsodium.org/public-key_cryptography/authenticated_encryption https://dev.to/paragonie/sodium-plus-a-positive-cryptography-experience-for-javascript-developers-2p08
	- signing without encryption: https://libsodium.gitbook.io/doc/public-key_cryptography/public-key_signatures
	- then also replace hashing by it! https://doc.libsodium.org/hashing/generic_hashing
- https://www.npmjs.com/package/libsodium-wrappers
- error handling: https://pkief.medium.com/global-error-handling-in-angular-ea395ce174b1 https://www.valentinog.com/blog/error/
- mailto links: https://stackoverflow.com/questions/30355577/mailto-links-not-opening-mail-app-on-android-in-cordova-app
- event capturing: https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation
- capacitor resources: https://capacitorjs.com/docs/guides/splash-screens-and-icons
- web share API: https://www.w3.org/TR/web-share/
- network: https://www.freecodecamp.org/news/how-to-check-internet-connection-status-with-javascript/ , https://enappd.com/blog/detect-wifi-and-data-network-in-ionic-5-apps/173/
- background mode: https://ionicframework.com/docs/native/background-mode
- accessibility: https://ionicframework.com/docs/native/mobile-accessibility https://github.com/phonegap/phonegap-mobile-accessibility
- local notifications: https://developmobileapplications.com/local-notification-in-ionic-capacitor-example https://capacitorjs.com/docs/apis/local-notifications https://ionicframework.com/docs/native/local-notifications https://whatwebcando.today/local-notifications.html
- services: https://www.joshmorony.com/when-to-use-providersservicesinjectables-in-ionic/
- swiping: https://ionicframework.com/docs/angular/slides
- gestures https://indepth.dev/posts/1256/gestures-in-an-angular-application
- efficient dom updates: https://eliteionic.com/tutorials/increasing-performance-with-efficient-dom-writes-in-ionic-2/
- sending emails from android: https://developer.android.com/guide/components/intents-filters
- magic links in android: https://developer.android.com/training/app-links/
- picking contacts in android: https://stackoverflow.com/questions/7330165/how-to-access-contacts-in-my-android-program
- reactive forms and validation https://ionicthemes.com/tutorials/forms-and-validation-in-ionic
	- https://www.elite-corner.com/2020/07/angular-email-validation-in-reactive-form-with-example.html
- buttons: https://www.uxmatters.com/mt/archives/2012/05/7-basic-best-practices-for-buttons.php
- pouchdb
	- cors: https://pouchdb.com/errors.html
	- add-cors-to-couchdb http://localhost:5984 -u admin -p password
- pgp https://www.loginradius.com/blog/async/using-pgp-encryption-with-nodejs/ and https://www.npmjs.com/package/openpgp#sign-and-verify-cleartext-messages
- symm encrypt:
  - https://javascript.plainenglish.io/a-simple-encryption-library-in-node-js-with-typescript-d72c294998bf
- logger:
	- https://ritzlgrmft.github.io/ionic-logging-service//service/classes/Logger.html
- blake2s https://github.com/dchest/blake2s-js

### Couchdb
- sessions https://docs.couchdb.org/en/stable/api/server/authn.html
- docker: https://github.com/apache/couchdb-docker/blob/master/README.md
- config: https://docs.couchdb.org/en/latest/config/couchdb.html?highlight=max_document_size
- best practices https://github.com/jo/couchdb-best-practices#document-modeling
- changes feed https://docs.couchdb.org/en/stable/api/database/changes.html#changes
  - continuous or eventsource w heartbeat, filter with _selector
- prevent user creation https://serverfault.com/questions/742184/couchdb-user-creation-without-authentication-standard-behavior
- validation https://stackoverflow.com/questions/50078005/creating-a-validation-with-couchdb-fauxton

### Storage: 
- https://pouchdb.com/2015/04/05/filtered-replication.html
- https://pouchdb.com/guides/replication.html
- https://www.joshmorony.com/case-study-a-complex-couchdbpouchdb-application-in-ionic/
- https://www.joshmorony.com/offline-syncing-in-ionic-2-with-pouchdb-couchdb/	
- https://github.com/ionic-team/ionic-storage

### I18n
- https://ionicframework.com/docs/v3/developer-resources/ng2-translate/
- https://phrase.com/blog/posts/localize-angular-applications-with-built-in-i18n-module/
- https://phrase.com/blog/posts/localizing-ionic-applications-with-ngx-translate/
- https://github.com/ngx-translate/core#4-define-the-translations
- direction
  - https://www.w3.org/International/questions/qa-html-dir
- crowdin:
  - glossary: https://support.crowdin.com/glossary/?q=glossary

