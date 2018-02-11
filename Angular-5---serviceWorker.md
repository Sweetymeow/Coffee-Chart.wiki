# Angular Service Worker
## Turning Web app to PWA

With the Angular Service Worker and the Angular CLI built-in PWA support, it's now simpler than ever to make our web application downloadable and installable, just like a native mobile application.

## Online Tutorials & Blogs
- [Angular service worker introduction](https://angular.io/guide/service-worker-intro)
- [Google- Service Worker: an Introduction](https://developers.google.com/web/fundamentals/primers/service-workers/)
- [Angular Service Worker - Step-By-Step Guide for turning your Application into a PWA](https://blog.angular-university.io/angular-service-worker/)
- [Lynda - PWA: serviceWorker](https://www.lynda.com/Angular-tutorials/Pre-caching-apps-shell-ngsw/590845/653493-4.html?autoplay=true)

## Key Points
1. The service worker life cycle
![](https://developers.google.com/web/fundamentals/primers/service-workers/images/sw-lifecycle.png)

2. The Angular service worker's behavior follows that design goal:

* Caching an application is like installing a native application. The application is cached as one unit, and all files update together.
* A running application continues to run with the same version of all files. It does not suddenly start receiving cached files from a newer version, which are likely incompatible.
* When users refresh the application, they see the latest fully cached version. New tabs load the latest cached code.
* Updates happen in the background, relatively quickly after changes are published. The previous version of the application is served until an update is installed and ready.
* The service worker conserves bandwidth when possible. Resources are only downloaded if they've changed.