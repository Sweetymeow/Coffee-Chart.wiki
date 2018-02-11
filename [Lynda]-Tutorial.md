## Chapter 5.2 Serving the app while offline
[Link](https://www.lynda.com/Angular-tutorials/Serving-app-while-offline/590845/653494-4.html?autoplay=true)
ngsw-manifes.json - NOT WORK
```json
{
  "routing": {
    "index": "/index.html",
    "routes": {
      "/": {
        "match": "exact"
      },
      "/coffee": {
        "match": "prefix"
      }
    }
  }
}

```