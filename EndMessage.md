An EndMessage is message that is shown at the end of the game. The game end is typically defined by a dependency (e.g. a Time dependency - 40 minutes after the game was started).

As the message is defined now, it enables two functions:
1) Issue a final sync. The user is instructed to find a place with Internet connection and sync all responses to the server.
2) Show a reset button. With pressing this button, the user is logged out on the mobile device so that a new session can be created. (see e.g. [Mijn Stad](https://play.google.com/store/apps/details?id=org.celstec.arlearn2.android.mijnstad))

# Java Bean

The corresponding [EndMessage java bean](https://github.com/ARLearn/java-beans/blob/master/src/org/celstec/arlearn2/beans/generalItem/EndMessage.java) documents the metadata that is represented by this message:
* _syncNecessary_: documents whether a final sync is necessary. If this is set to true, the client must check if all actions/responses are synced with the server. If not a screen must be shown with a rich text and a button to start the manual syncing
 * _richTextSyncNotReady_ the rich text that is shown when actions/responses are not yet synced with the server
 * _syncButtonText_ the label of the button that starts the sync process
* showReset: documents whether a user should be able to reset the game now. This message part of the message is shown when either (syncNecessary == false) or when all actions/responses have been synced succesfully. If set to true a message is shown with:
 * _resetText_ the label of the button that resets the game
 * _richTextSyncReady_ the rich text to display on this page



