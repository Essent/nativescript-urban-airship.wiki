# Deeplinking (WIP)

## What they are
In the context of the World Wide Web, deep linking is the use of a hyperlink that links to a specific, generally searchable or indexed, piece of web content on a website (e.g., "http://example.com/path/page"), rather than the website's home page (e.g., "http://example.com/").

## How does it relate to this plugin
The UrbanAirShip platform is capable of working with deeplinks. The next section is an example and a proposal of such implementation whilst using NativeScript. Both iOS and Android have a different implementation of how their application life-cycle works. Let's start with Android.

### Android 
First you will need to create a new custom activity.

```typescript

import { setActivityCallbacks, AndroidActivityCallbacks } from 'ui/frame';
import { ad } from 'utils/utils';
import { setString } from 'application-settings';

declare const com;

@JavaProxy('com.tns.DeepLinkActivity')
class DeepLinkActivity extends android.app.Activity {
    private _callbacks: AndroidActivityCallbacks;

    protected onCreate(savedInstanceState: android.os.Bundle): void {

        if (!this._callbacks) {
            setActivityCallbacks(this);
        }

        super.onCreate(savedInstanceState);

        const intent = this.getIntent();
        if (!intent || !intent.getData()) {
            this.finish();
        }

        const intentData = intent.getData();
        let path = intentData.getPath();

        // check deeplink path (your implementation may vary)
        if (path && path !== '/' && path !== '') {
            // remove prefix slash and save to settings
            path = path.slice(1);
            setString(<yourKey>, path);
        }

        // handle deep links when app isn't yet started
        const started = ad.getApplication().getMainStarted();
        if (!started) {
            const mainIntent = new android.content.Intent(this, com.tns.YourApplication.class); //Uses reflection to check which class content to use
            this.startActivity(mainIntent);
        }

        this.finish();
    }

    protected onSaveInstanceState(outState: android.os.Bundle): void {
        this._callbacks.onSaveInstanceState(this, outState, super.onSaveInstanceState);
    }

    protected onStart(): void {
        this._callbacks.onStart(this, super.onStart);
    }

    protected onStop(): void {
        this._callbacks.onStop(this, super.onStop);
    }

    protected onDestroy(): void {
        this._callbacks.onDestroy(this, super.onDestroy);
    }

    public onBackPressed(): void {
        this._callbacks.onBackPressed(this, super.onBackPressed);
    }

    public onRequestPermissionsResult(requestCode: number, permissions: Array<String>, grantResults: Array<number>): void {
        this._callbacks.onRequestPermissionsResult(this, requestCode, permissions, grantResults, undefined);
    }

    protected onActivityResult(requestCode: number, resultCode: number, data: android.content.Intent): void {
        this._callbacks.onActivityResult(this, requestCode, resultCode, data, super.onActivityResult);
    }
}
```

Update your AndroidManifest.xml file to contain the following credentials
```xml

```



