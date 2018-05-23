## **1. Add manifest file**

* Add a new file called `manifest.json` to your project.

* Add the following to the `manifest.json`
>
    {
      "short_name": "",
      "name": "",
      "icons": [
        {
           "src":"",
           "sizes": "",
           "type": ""
        }
      ],
      "start_url": ""
      "background_color": "",
      "Theme_color": "",
      "display": "standalone"
    }
>

## **2. Add reference to manifest in index**

* Add the following to the head of `index.html`:
>
    <link rel="manifest" href="/manifest.json">
>


## **3. Add the manifest to the angular-cli.json**

* Add `manifest.json` to the following array in `.angular-cli.json`:
>
    "assets": [
        "assets",
        "favicon.ico",
        "manifest.json",
        ...
    ]
>


## **4. Add details to manifest.json**

* `name` and `short-name`: These should have the name of your application 
    * `short-name` is a shorter version of the name for display purposes, for more info: https://developer.chrome.com/apps/manifest/name 

* `name` and `short-name`: These should have the name of your application 
    * `short-name` is a shorter version of the name for display purposes, for more info: https://developer.chrome.com/apps/manifest/name 

