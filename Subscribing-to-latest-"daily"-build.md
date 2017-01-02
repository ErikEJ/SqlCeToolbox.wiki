Visual Studio is capable of subscribing to extension feeds, so you will be notified of any updates, and Visual Studio 
2015and later can automatically update your extensions.

The daily build is available on [Open VSIX gallery](http://VSIXgallery.com)

## Feed URL

The feed URL for the Visual Studio Toolbox is: http://vsixgallery.com/feed/extension/41521019-e4c7-480c-8ea8-fc4a2c6f50aa

The feed URL for the SSMS Toolbox is: http://vsixgallery.com/feed/extension/d6c77c32-fe4b-4f6d-ad5d-f7b755212760

## Setup

In Visual Studio go to Tools -> Options -> Environment -> Extensions and Updates.
![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/VSIX1.png)

Click the **Add** button and fill in the name and URL fields.

**Name:** Give it a name you like

**URL:** http://vsixgallery.com/feed/extension/41521019-e4c7-480c-8ea8-fc4a2c6f50aa

or 

**URL:**http://vsixgallery.com/feed/extension/d6c77c32-fe4b-4f6d-ad5d-f7b755212760

And finally click the **Apply** button.

That's it. You've now added the nightly feed to Visual Studio and updates will start to show up in Tools -> Extensions and Updates dialog (or be installed automatically)

## Extensions and Updates

You can now see the updates coming in to the Tools -> Extensions and Updates dialog.
![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/VSIX2.png)
