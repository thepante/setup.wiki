As the `userChrome.css` and `userContent.css` files to modify the Firefox UI and page contents with CSS: there is a way to run `.js` scripts to modify the Firefox interface too.

In order to make Firefox load those custom scripts, it's needed to set up a some files that help to make it happen: the method I use is the one [from alice0775](https://github.com/alice0775/userChrome.js), with its loader version 3.0.59mod.

## Folders needed
You'll need to know the location of two directories: the *Firefox installation* folder, and your *Firefox profile* folder. If you already know where are them, just skip to 'Installation steps'.

To check out where are them, in your address bar type `about:support` and press enter.<br>
In `Application Basics` section you'll see:
* `Profile Directory` → the path to your Firefox profile. Click that `Open Directory` button to open it.
* `Application Binary` → the path of your Firefox binary, which is in the *Firefox installation* folder.

## Installation steps
1. Download [the .zip with the files](https://github.com/thepante/setup/files/6406862/subScript-loader-3.0.59.zip) or get them [from the alice0775's repo](https://github.com/alice0775/userChrome.js/tree/master/72)
2. There's a `userChrome.js`, copy that file inside your profile's `chrome` folder.*
3. Copy them: Inside `firefox-folder` are the files that goes inside your Firefox installation folder:
    - `config.js` in the root of it
    - `config-prefs.js` inside `defaults` → `pref` folder

> \* The `chrome` folder should be inside your *Firefox profile* directory. If it doesn't exists, just create it.<br>That folder is where all the custom css/js are going to be placed.

### With that done, you are ready to use custom scripts
From now on, when Firefox is executed it will load any `.uc.js` file that is inside your profile's `chrome` folder.<br>
For example, now you can use the [`FloatingScrollbar.uc.js`](https://github.com/thepante/setup/blob/master/.mozilla/firefox/X.default/chrome/FloatingScrollbar.uc.js), which does what its name suggests.