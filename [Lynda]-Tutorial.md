## Angular.io Official Doc

- [Service worker configuration](https://angular.io/guide/service-worker-config)

The `src/ngsw-config.json` configuration file specifies **which files and data URLs the Angular service worker should cache**(配置缓存的文件和路径) and how it should update the cached files and data. The CLI processes the configuration file during ng build --prod. Manually, you can process it with the ngsw-config tool:
```
ngsw-config dist src/ngsw-config.json /base/href
```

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