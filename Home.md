# Overview
Http-backend-proxy is a node module for use with the [AngularJS Protractor][protractor] end-to-end testing framework.  It allows you to make configuration calls to [$httpBackend][httpBackend] from within Protractor itself as well as share data and functions between the test environment and the browser.  At this point the proxy has a reasonably robust feature set including
* Buffering of calls to the browser maximize performance.
* The ability to share data and code between the protractor tests and the browser to further enhance fully encapsulated tests.
* The ability to configure the $httpBackend at page load so that HTTP calls made during page initialization are mockable.
* Available as an npm module with full test converge and regular Travis CI builds.

Being able to configuring the mock back end along side the tests that depend upon it improves the modularity, encapsulation and flexibility of integration tests.  The proxy allows $httpBackend to live up to its full potential, making it easier to test angular web applications in abstraction from their back end services.

[httpBackend]: http://docs.angularjs.org/api/ngMockE2E/service/$httpBackend
[protractor]: https://github.com/angular/protractor

#Documentation 

The following general topics are available.

[Usage](Installation & Usage)
* [Installation](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#installation)
* [Accessing the Proxy](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#basic-usage)
* [$httpBackend API](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#httpbackend-api)
* [Buffering](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#buffered-mode)
* [Sharing Data/The Context Object](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#calling-functions-and-sharing-data-between-tests-and-browser)
* [Configuring on Page Load](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#configuring-httpbackend-upon-page-load)
* [Resetting the Mock](https://github.com/kbaltrinic/http-backend-proxy/wiki/Installation-&-Usage#resetting-the-mock)

[The Test Harness & Setting up a Development Environment](https://github.com/kbaltrinic/http-backend-proxy/wiki/)

[Release Notes](https://github.com/kbaltrinic/http-backend-proxy/wiki/)

# Credits
The proxy itself is my own work.  However parts of the test application and project structure, etc. are based off of [the angular-seed project](https://github.com/angular/angular-seed).  This includes significant parts Test Harness documentation.

#License

This software is release under the [MIT license](https://github.com/kbaltrinic/http-backend-proxy/blob/master/LICENSE).

# Getting Help & Reporting Bugs
For bugs feature requests and support, please [post an issue](https://github.com/kbaltrinic/http-backend-proxy/issues)

# Contributing
Pull requests are welcome.  All I ask is that you do your best to follow ambient coding style of the application and provide appropriate test coverage for all changes.  

See the [Test Harness page](https://github.com/kbaltrinic/http-backend-proxy/wiki/Development-Using-the-Test-Harness-Application) for information on setting up your development environment.

By submitting a pull request you are attesting that you own or have a valid license to the code being submitted such that you have the right to provide it irrevocably for release under the MIT license.