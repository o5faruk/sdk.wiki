### `buildfire.dialog`

**Dialog** is used to show the dialogs in app and control panel. Whether you want to display an alert that needs to grab users attention, ask for a confirmation or perform a more complex operation inside a dialog window, `buildfire.dialog` has all of it covered.
This is a built-in API that allows your control or widget to use built-in dialogs.

### Methods
#### `alert(options, callback)` 
The alert method displays an alert popup with a specified message and an OK button. An alert popup is often used if you want to make sure information comes through to the user.
  * `options`: object
    * `title`: string (optional), by default 'Alert'
    * `subtitle`: string (optional)
    * `message`: string
    * `isMessageHTML`: boolean (optional), specifies whether message should be rendered as html instead of plaintext, by default false
    * `okButtonText`: string (optional), by default 'Ok'
  * `callback(err, data)`: callback function after the end user clicked on button. Data is always undefined since there is only one button that can be clicked. 

#### Examples
> Minimal usage
```javascript
buildfire.dialog.alert({
    message: "You don't have permission to access this section!"
})
```
> More customisation
```javascript
buildfire.dialog.alert({
    title: "Access Denied!",
    subtitle: "Operation not allowed!",
    message: "You don't have permission to access this section!"
})
```

> Example with html and callback
```javascript
buildfire.dialog.alert({
    title: "Access Denied!",
    subtitle: "Operation not allowed!",
    message: `You don't have permission to access this section! Ask your site administrator to enable this for you! More info <a href="#">here</a>`,
    isMessageHTML: true
}, (err, data) => {
    if(err) console.error(err);

    buildfire.analytics.trackAction("access-denied")
})
```


#### `confirm(options, callback)`
The confirm method displays a confirm dialog with a specified message, along with a Confirm and a Cancel button. A confirm dialog is often used if you want the user to verify or accept something.
  * `options`: object
    * `title`: string (optional), by default 'Are you sure?'
    * `message`: string
    * `size`: string (optional), by default 'sm', sizes available: `sm` small popup, `md` medium popup ,`lg` large popup
    * `confirmButton`: object (optional)
        * `text`: string (optional), button text, by default the value is `Confirm`
        * `key`: string (optional), button key, by default the value is `confirm`, to be use in the callback to know what button the user clicked
        * `type`: string (optional), to be use to show the button style, by default the value is 'primary'. types available: `default`, `primary`, `success`, `info`, `warning`, `danger`
    * `cancelButton`: object (optional)
        * `text`: string (optional), button text, by default the value is `Cancel`
        * `key`: string (optional), button key, by default the value is `cancel`, to be use in the callback to know what button the user clicked
        * `type`: string (optional), to be use to show the button style, by default the value is 'default'. types available: `default`, `primary`, `success`, `info`, `warning`, `danger`
  * `callback(err, data)`: callback function after the end user clicked on button. Data contains the selected button object ex: `{selectedButton:{text:"Confirm", key:'confirm'}}`

#### Example
````
buildfire.notifications.confirm({
        title:"Are you sure?"
        ,message:"Are you sure to delete this record?"
        ,confirmButton: {text: 'Yes', key:'yes', type: 'danger'}
        ,cancelButton: {text: 'No', key:'no', type: 'default'}
        },function(e,data){
             if(e) console.error(e);
             if(data) console.log(data);
});
````

#### `showDialog(options, callback)`
*This function only available on Control section of your plugin*, The showDialog method displays a popup with a specified title and message. A showDialog popup is used if you want to build a popup with generic buttons.
  * `options`: object
    * `title`: string
    * `message`: string (optional)
    * `size`: string (optional), by default 'sm', sizes available: `sm` small popup, `md` medium popup ,`lg` large popup
    * `buttons`: array of objects (optional)
        * `text`: string
        * `key`: string, to be use in the callback to know what button the user clicked
        * `type`: string (optional), to be use to show the button style, by default the value is 'default'. types available: `default`, `primary`, `success`, `info`, `warning`, `danger`
  * `callback(err, data)`: callback function after the end user clicked on button. Data contains the selected button object ex: `{selectedButton:{text:"button text", key:'button key'}}`

#### Example
````
buildfire.notifications.showDialog({
        title:"options available"
        ,message:"Please select the t-shirt size"
        ,buttons: [{text: 'Small', key:'small', type: 'default'}, {text: 'Medium', key:'medium', type: 'default'}, {text: 'Large', key:'large', type: 'default'}]
        },function(e,data){
             if(e) console.error(e);
             if(data) console.log(data);
});
````

#### `prompt(options, callback)`: 
*This function only available on widget section*
  * `options`: object
    * `title`: string
    * `message`: string (optional)
    * `buttonLabels`: Array of strings specifying button labels (Array) (Optional, defaults to ["OK","Cancel"])
    * `defaultText`: Default textbox input value (String) (Optional, Default: empty string)
  * `callback(err, data)`


#### `beep(options, callback)`: 
*This function only available on widget section*
  * `times`: The number of times to repeat the beep. (Number)
  * `callback(err, data)`


#### `vibrate(options, callback)`: 
*This function only available on widget section*
  * `milliseconds`: Milliseconds to vibrate the device. (Number).
  * `callback(err, data)`

## Advanced
* [Push Notifications](https://github.com/BuildFire/sdk/wiki/BuildFire-Push-Notifications-API)
* [Local Notifications](https://github.com/BuildFire/sdk/wiki/BuildFire-Local-Notifications-API)