
# Notes
The NotesAPI allows users to create and manage notes for app content. Saved notes appear under the "notes" section of the side munu. 

# Usage
The BuildFire SDK provides the ability to add, delete, and fetch notes.
 * `buildfire.notes.openDialog` Opens the notes screen where user can add notes.
 * `buildfire.notes.onSeekTo` A function that is called when navigating from notes to media content
 * `buildfire.notes.getByItemId` Checks if there is at least one note associated with itemId without opening notes screen. Also returns total number of notes.

## Adding Notes
`buildfire.notes.openDialog(options, callback)`
### Options
 * `itemId {String|Number}`: unique identifier
 * `title {String}`: title of the item the note will belong to, will be displayed on the notes page
 * `imageUrl {String}`: icon for the item the note will belong to, will be displayed on the notes page
 * `timeIndex {Number}`: optional, if adding notes to a video this allows the video to skip to the time when the user added the note. Expressed in seconds.

### Callback
Callback returns 2 items, error and data.
#### Error
Error will indicate if there was any error while notes dialog is opened, otherwise it will return `null`

#### Data
 * `itemId {String|Number}`: unique identifier passed in options
 * `hasNotes {Boolean}`: indicates whether there is at least 1 note associated with itemId
 * `noteCount {Number}`: total number of notes associated with itemId

### Example
```javascript
const options = {
 itemId: 'MY_VIDEO_ID',
 title: 'Crazy cat jumping over the fence!',
 imageUrl: 'https://example.com/image.jpg',
 timeIndex: 22
};

const callback = (err, data) => {
    if (err) return console.error(err);

    const { hasNotes, noteCount, itemId } = data;

    if (hasNotes) {
        console.log(`Video with id ${itemId} has ${noteCount} notes!`)
    } else {
        console.log(`No notes yet!`)
    }
}

buildfire.notes.openDialog(options, callback)
```

## Handling note opens
The app will navigate to the plugin to which the note belongs, and will pass note data through [deeplinking](https://github.com/BuildFire/sdk/wiki/Deep-Links).

This can be useful in cases where the plugin has internal navigation, which must be triggered when the note is opened. The following example shows how a plugin may use the payload to navigate to a specific YouTube video.

```javascript
buildfire.deeplink.getData(data => {
 if (data && data.link) {
  // use link to navigate to item
 }
});
```

### Consuming the timeIndex
If you have a video associated with an item, pass its current time to `openDialog` as timeIndex. If the item is later on opened through the notes screen, BuildFire will trigger an event used to seek to the specified time. 

> An example of using `onSeekTo` with the YouTube API
```javascript
buildfire.notes.onSeekTo(function (data) {
    window.player.seekTo(data.time);
});
```
> One more example using different video player
```javascript
buildfire.notes.onSeekTo(function (data) {
    NowPlaying.changeTime(data.time);
});
```

## Check if there is at least 1 note on given itemId
`buildfire.notes.getByItemId(options, callback)`

Can be used to check if itemId has note without opening the notes dialog and returns total number of notes.

### options 
 * `itemId {String|Number}`: unique identifier

### callback
 * `itemId {String|Number}`: unique identifier passed in options
 * `hasNotes {Boolean}`: indicates whether there is at least 1 note associated with itemId
 * `noteCount {Number}`: number of notes associated with itemId

```javascript
const options = {
  itemId: 'CHAPTER_ID',
};

const callback = (err, data) => {
    if(err) return console.error(err);

    console.log(data)

    const { hasNotes, noteCount, itemId } = data;

    if (hasNotes) {
        console.log(`Chapter ${itemId} has ${noteCount} notes!`)
    } else {
        console.log(`Chapter ${itemId} does not have a single note yet!`)
    }
}

buildfire.notes.getByItemId(options, callback)
```

## Editing and Deleting notes
The user manages their notes for an item through the notes dialog that is accessed through menu or opened programatically using openDialog. Once there, they can add, edit or remove notes. 