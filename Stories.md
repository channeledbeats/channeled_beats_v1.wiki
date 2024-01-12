# Producer Uploading a Beat

* Producer realized the album is wrong and clicks "Edit Beat"
* Producer selects a different album

# Producer

## Producer -- Creating an Account

* Producer clicks "Upload Beat" and the AuthenticationRequired page opens (and sets OnAuthenticatePage to "/upload")
* Producer clicks "Sign Up"
* Producer enters "Account Name", "Password", "Repeat Password" and submits
* Producer sees message "Please confirm your email address at EMAIL"
* Producer opens email, clicks account confirmation link
* Producer is redirected to OnAuthenticatePage, in this case "upload" (the Upload page)

## Producer -- Creation - Reading Upload Instructions

* Producer clicks on "How to export Beat from FL Studio" and reads instructions
* Producer clicks "Upload Beat Now" to be redirected upload page

## Producer -- Creation - Entering Basic Beat Information

* Producer enters the name of the Beat
* Producer selects "Create new Album"
* Producer Enters name of album and selects an album cover to upload
* Producer clicks "Select Original Beat" under the "Is this Beat a remix?" and a large search box opens
* Producer enters name of remixed beat or artist
* Producer clicks play to playback on various beats until the correct one is found
* Producer clicks "Select" on correct remixed beat and the search box closes
* Producer selected the wrong remixed beat and therefore clicks "Clear" button on remixed beat

## Producer -- Creation - Adding Channels

* Producer clicks "Add Channels" and is met with an upload dialog. Empty channels (with no sound) are grayed out and are marked as "Empty" these are not uploaded.
* Producer removes channel that would've been uploaded by clicking 'X'

## Producer -- Creation - Adding Groups

* Producer enters group name under the "New Group" section and clicks "Add Group"
* Producer realizes group name was spelled wrong and enters another name in the group name input field.
* Producer deletes group by clicking the "X" symbol
* Producer creates another group
* Producer assigns a channel to that group by, in the channel box, selecting the group name in a selection dropdown
* Producer assigns another channel to that group by clicking the drag symbol and dragging the channel onto that group
* Producer changes the color of that group by selecting a color from the color dropdown in the group. All channels in the group also get that color.

## Producer -- Creation - Adding Channel Selections

* Producer clicks "Toggle All" to deselect all channels
*	Producer selects a few channels then under "Save Channel Selection" enters a name for the selection and finally clicks "Save"

## Producer -- Creation - Playback

* Producer selects a position of the song he wants to play back, then presses the play button.
* Producer presses the pause button to pause playback

## Producer -- Creation - Upload

* Producer clicks "Upload Beat Now" and is redirected to the upload page which displays the conversion (to ogg) and upload progress of all channels.
* Producer is redirected to the beat page once it's uploaded

## Producer -- Editing

* Producer clicks "Manage My Beats"
* Producer selects beat from list and clicks edit and edit page opens
* Producer edits basic beat info, groups, channel selections (channels themselves cannot be added or removed after upload)

## Producer -- Deletion

* Producer clicks "Manage My Beats"
* Producer selects beat from list and clicks delete

# Logged Out Consumer

## Logged Out Consumer -- Searching Beats on Home Page

* Consumer opens app and the "Home" page opens. This page is a mix of a landing page, search page and trending page
* Consumer enters a beat name in the search field and the search results appear
* Consumer clicks play on search result and the result immediately plays back and displays a player at the bottom of the screen
 
## Logged Out Consumer -- Saving Custom Channel Selections show Account required Message

* Consumer clicks on the "Split" button of a beat in the search results and the split page opens
* Consumer clicks on the selection preset "Instrumental" and only the instrumental channels remain selected
* Consumer deselects a channel and the "Save Channel Selection" input field and button appear.
* Consumer enters a channel selection name and clicks the button. A popup appears "This feature requires an account .. Login / Sign Up ?"

## Logged Out Consumer -- Searching Beats on Arist's Page

* Consumer clicks on the artist's name on a beat on the home trending page. The "Artist" page is opened.
* Consumer clicks play on a beat in the artist's page, and it begins playing
* Consumer clicks "By Release Date" and the artist's beats are now ordered by that and grouped by album instead of by playback count
* Consumer enters a beat name in the search field and immediately the beat list is filtered according to that search

## Logged Out Consumer -- Channel Selection Non-Persistence

* Consumer goes to homepage, clicks split on a trending song
* Consumer selects channels on that song
* Consumer goes to homepage again, clicks split on another trending song
* Consumer goes back to homepage, clicks split on the initially split song and the channel selection was discarded and is back to default
* Consumer clicks on "Add to Playlist" on a beat. A popup appears "This feature requires an account .. Login / Sign Up ?"
* Consumer doesn't want to log in and clicks "Cancel"

# Logged In Consumer

## Logged In Consumer -- Adding a beat to a Playlist

* Consumer clicks on "Add to Playlist" on a beat. The AddToPlaylist page opens up.
* Consumer enters new playlist name under the "New Playlist" section and clicks "Add to Playlist" then the playlist opens up

## Logged In Consumer -- Channel Selection Persistence

* Consumer clicks "Split" on a track on the home page trending list
* Consumer selects some channels
* Consumer goes back, clicks "Play" on another trending song
* Consumer clicks "Split" again on the first selected song and the selected channels were saved from the previous time

## Logged In Consumer -- Playing from the Playback History

* Consumer clicks on "Playback History" and a list of previously played beats loads
* Consumer clicks play on a beat that isn't the newest in the playback history (playing a beat from history doesn't affect history)
