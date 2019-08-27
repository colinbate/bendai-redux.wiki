# Client side development

My initial idea was to make this as client heavy as possible. In fact at one point the idea was to have the APE server be the only server and everything be driven by the client, but I now realize that might be a tad rash. And counter to using this as a broader learning exercise.

## Javascript

I'm a huge JavaScript fan, and so it will feature heavily in this project. In particular, the excellent [jQuery library](http://www.jquery.com) ([API](http://api.jquery.com)). And as I mentioned, the [APE project](http://www.ape-project.org) library will likely be featured as well, but only if it fits with what we end up doing. I think it will because being able to send messages out to the clients in near real-time is fairly essential for a gaming situation.

My goal is to try and find a clean and easy way to manage and maintain the javascript resources in the project, so expect fairly regular refactoring as I/we determine what works best.

## Modules

I've broken the javascript up into modules. Each module loads via the `jQuery.getScript()`. Asynchronous, but doesn't allow Firebug access. There is a core `bendai.js` file, which initializes the Bendai class and the main bendai object. All of the modules augment this class/object. Until we can formalize some sort of internal documentation system, I will try to document the API here.

* [[bendai|api-bendai]]
* [[player|api-player]]
* [[party|api-party]]