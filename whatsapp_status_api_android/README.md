# Share to Whatsapp Status

## Android Sample App

This is an Android sample app with integrations for sharing to Whatsapp status. After running the
app, you will reach a screen where you can upload media from your phone's gallery app.

You can choose to share with or without a sticker.

The integration code is available under `app/src/main/java/com/example/sharetowhatsappstatus`.

## Required Software

In order to run the sample app you will need to install some required software, as follows:

- Android Studio
- Android AutoUpgrader
- Android NDK
- Java Runtime AutoUpgrader
- Adopt OpenJDK 8

## Running the Project

1. Open the sample app project on Android Studio.
2. Enable dev mode on your *Android phone*.
3. Connect your phone to your Mac or PC using a USB cable.
4. Your phone should appear on the devices tab in Android Studio.
5. Select your phone and click on the play button. The app should load on your phone.

> **Enabling Dev Mode on Your Android Phone**
>- Open the Settings App.
>- Scroll down to About Phone.
>- Tap Software Information.
>- Tap Build number seven times.
>- Enter your pin or password.
>- Go back to the initial screen of the Settings App and the Developer Options tab should be there.
>- Access the Developer Options on your phone and enable USB debugging.

# Implement Share to Status API
Android implementation uses implicit intents to launch WhatsApp Status and pass it content.
Your sharing flow should:
Instantiate an implicit intent with the content you want to pass to the WhatsApp app
Start an activity for result and check that it can resolve the implicit intent
Resolve the activity if it is able to

# Data
You send the following data when you Share to Status. 

Parameter name	Type	Description
source_app_package_name	String	Required
The unique identifier of your app on a device
share_type	String	Required
Sharing type to be used for composer flow

Always pass: “SHARE_TO_STATUS”
android.intent.extra.STREAM	String	Optional
URI to background media asset that is a local file on the device

Images
Supported formats: JPG, PNG
Recommended Minimum dimensions: 720px x 1280px

Videos
Supported formats: MOV, MP4, WebM
Supported resolutions: 720p, 1080p
Duration: Up to 60 seconds
Recommended aspect ratio: 9:16
foreground_media	String	Optional
URI to foreground media asset that is a local file on the device

Supported formats: JPG, PNG

Additional media to show in the foreground. This can only be an image.

You must pass WhatsApp a background asset, a foreground asset, or both.
background_color	String	Optional
hex_color

A solid background based on the color is applied to the status.

If both color and background asset are defined, the asset takes precedence.
color_gradient_top
color_gradient_bottom	String	Optional
hex_color

A gradient background based on the two colors is applied to the status.

If both gradient and color are defined, the gradient takes precedence.

If both gradient and background asset are defined, the asset takes precedence.

# Share background and foreground media
This example sends a background layer image asset and a foreground layer image asset to WhatsApp Status.
```
val shareIntent: Intent = Intent(Intent.ACTION_VIEW).apply {
data = Uri.parse("https://wa.me/status")

putExtra("source_app_package_name", app_package_name)
setPackage("com.whatsapp")

//Decides on which media composition flow
putExtra("share_type", "SHARE_TO_STATUS")


//Background media
//Uri must be granted FLAG_GRANT_READ_URI_PERMISSION
putExtra(Intent.EXTRA_STREAM, Uri.parse("uriToImage"))

//Foreground media
//Uri must be granted FLAG_GRANT_READ_URI_PERMISSION
putExtra("foreground_media", Uri.parse("uriToImage"))

context.grantUriPermission(packageName, Uri.parse("uriToImage"), Intent.FLAG_GRANT_READ_URI_PERMISSION)

flags = Intent.FLAG_GRANT_READ_URI_PERMISSION
}


// Verify that the activity resolves the intent and start it
startActivityForResult(shareIntent, 0)
```

# Share background assets
The code example sends an image as background to WhatsApp Status.
```
val shareIntent: Intent = Intent(Intent.ACTION_VIEW).apply {
data = Uri.parse("https://wa.me/status")

putExtra("source_app_package_name", app_package_name)
setPackage("com.whatsapp")

//Decides on which media composition flow
putExtra("share_type", "SHARE_TO_STATUS")

//Background media
//Uri must be granted FLAG_GRANT_READ_URI_PERMISSION
putExtra(Intent.EXTRA_STREAM, Uri.parse("uriToImage"))



flags = Intent.FLAG_GRANT_READ_URI_PERMISSION
}



// Verify that the activity resolves the intent and start it
startActivityForResult(shareIntent, 0)
```

# Share foreground assets
This example sends a foreground layer image asset and a set of background layer colors to WhatsApp Status. If you don't specify the background layer colors, the background layer color defaults to the most dominant color.
```
val shareIntent: Intent = Intent(Intent.ACTION_VIEW).apply
{ data = Uri.parse("https://wa.me/status")

putExtra("source_app_package_name", app_package_name)
setPackage("com.whatsapp")

//Decides on which media composition flow
putExtra("share_type", "SHARE_TO_STATUS")

//Foreground media
//Uri must be granted FLAG_GRANT_READ_URI_PERMISSION
putExtra("foreground_media", Uri.parse("uriToImage"))

context.grantUriPermission(packageName, Uri.parse("uriToImage"),
Intent.FLAG_GRANT_READ_URI_PERMISSION)

//Background color
putExtra("background_color", "hex_color")
//OR
putExtra("color_gradient_top", "hex_color")
putExtra("color_gradient_bottom", "hex_color")


flags = Intent.FLAG_GRANT_READ_URI_PERMISSION
}


// Verify that the activity resolves the intent and start it startActivityForResult(shareIntent, 0)
```
## License

Share to Whatsapp Status Android is Meta Platform Policy licensed, as found in the LICENSE file.
