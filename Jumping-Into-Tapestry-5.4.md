**Here's what it's like, step by step, to upgrade an existing Tapestry web app to the latest 5.4 beta -- as of April 2015**

_[Note: this blog post was originally written for 5.4 Alpha 3 but has been updated for beta 26 -- BH 2014-03-14]_

Tapestry 5.4 is coming.

The next major version of [Apache Tapestry](http://tapestry.apache.org) promises a lot of client-side improvements. There's a new [JavaScript module system](http://tapestry.apache.org/javascript-modules.html) based on Require.js, the inclusion of Twitter Bootstrap, automatic runtime compiling of Less to CSS and [CoffeeScript to JavaScript](https://tapestry.apache.org/coffeescript.html) and a new JavaScript abstraction layer that lets you plug in your preferred JavaScript framework, with jQuery and Prototype as the initial choices.

Tapestry's built-in components have been re-coded to use the new JavaScript layer rather than directly relying on Prototype and Scriptaculous. In your own apps, you can choose to use the new JavaScript layer or code directly to jQuery or Prototype. Most people will probably do the latter, unless they are writing a general-purpose component that they intend to release for others to use.

Of course, just between you and me, for a while now most new Tapestry-based projects have _already_ been using jQuery. The 3rd-party [Tapestry5-jquery](http://tapestry5-jquery.com/) module from Atos WorldLine has been available for almost 3 years, and it's pretty solid.

Alpha and Beta releases of Tapestry 5.4 has been out for a while now, and most early adopters report that it's working pretty well. Some bugs have been found that need to be fixed, of course, but that's what beta releases is for.

## Walking Up to the Edge

For a long time, at infrequent intervals, I've been working on a little web app called "Component World". It's just a simple little registry of information about Tapestry-compatible components and modules. Tapestry users have created _hundreds_ of Tapestry add-ons in the last several years, and Component World's purpose is to make it easier for people to find them.

I intend for Component World to become part of the official Tapestry documentation some day, if I can ever get it finished. For compatibility, I copied the style of the Tapestry docs very closely. Here's a screenshot of the Home page:

![Screenshot: Original](http://people.apache.org/~bobharner/blog/screenshot-original.png)

Component World is currently using Tapestry 5.3.6 for its view layer, Tapestry IOC 5.3.6 for its services layer, Cayenne 3.0.2 for the ORM, and Derby 10.9.1.0 for the database. Incidentally, Component World embeds the Derby database in the app, rather than as a stand-alone server, just to be different.

With the Tapestry 5.4 release on the horizon, I think it's about time to upgrade Component World's Tapestry layer and see how it shakes out. We'll use the latest 5.4 release, which as of this writing is beta 26.

Component World uses Maven. So upgrading the Tapestry version starts with simply changing the pom.xml, as described on the Tapestry [Download](http://tapestry.apache.org/download.html) page.

But hold on, let's think about this first. Reading over [How to Upgrade](http://tapestry.apache.org/how-to-upgrade.html), we're reminded that there are some things we should do _before_ upgrading:

* *Check 3rd Party compatibility:* Is our app using any 3rd party libraries that may not be compatible with this new version of Tapestry? Such libraries usually lag behind the official Tapestry release, and certainly behind the beta versions. We've got none.
* *Find and replace all calls to deprecated APIs:* The "Problems" view in Eclipse can help find these. (For Component World the only problems are warnings from Cayenne, saying "serializable class XXX does not declare a static final serialVersionUID field". They're harmless.)
* *Read the release notes:* They're at [Release Notes 5.4](http://tapestry.apache.org/release-notes-54.html).
* *Upgrade one step at a time:* Component World already uses the latest stable release (5.3.6), so we're okay there.

## Diving In

Now we'll update the Maven POM:

*pom.xml (partial)*
```xml
<dependency>
  <groupId>org.apache.tapestry</groupId>
  <artifactId>tapestry-core</artifactId>
  <version>5.4-beta-26</version>
</dependency>
```

We'll need to use the Apache staging repository for beta releases:

*pom.xml (partial)*
```xml
<repositories>
  ...
  <repository>
    <id>apache-staging</id>
    <url>https://repository.apache.org/content/groups/staging/</url>
  </repository>
</repositories>
```

After Maven downloads the new dependencies, we're ready to go:

    mvn jetty:run

_Actually, I prefer to use Maven from within Eclipse, using the m2e plugin. So the `jetty:run` goal is run via an Eclipse Run Configuration._

Okay, the app has built and started up just fine:

    Application 'app' (version 1.0-SNAPSHOT) startup time: 292 ms to build IoC Registry, 1,454 ms overall.
     ______                  __             ____
    /_  __/__ ____  ___ ___ / /_______ __  / __/
     / / / _ `/ _ \/ -_|_-</ __/ __/ // / /__ \ 
    /_/  \_,_/ .__/\__/___/\__/_/  \_, / /____/
            /_/                   /___/  5.4-beta-26 (development mode)

## Belly Flop

Next, I point my browser to http://localhost:8080/components/ and immediately see a _horrible mess_. Since Tapestry 5.4 now includes Twitter Bootstrap by default, my carefully polished user interface is now butchered:

![Screenshot: Botched](http://people.apache.org/~bobharner/blog/screenshot-bootstrap-botch.png)

The big yellow alert is telling me that I need to remove the zone "update" parameter (which no longer functions in 5.4, because it relied on Scriptaculous) at EntryList.tml:26:

```xml
<t:zone id="details" t:id="details" update="show">
```

I can fix that right now, or I can dismiss the alert and deal with it later. Tapestry will remind me again every time I restart my app (if not in production mode). That's probably a little heavy-handed, especially since my **update="show"** zone parameter had turned off the Scriptaculous flashing yellow highlight effect anyway, but at least Tapestry is trying to be helpful.

However, the bigger problem is the layout. The whitespace is borked, the link and heading colors are botched, and the text alignment is bungled. Okay, sure, those are all fixable, but it's damned annoying that upgrading to Tapestry 5.4 has totally changed the look and feel of my app. At this point, with this app, Bootstrap is more hindrance than help.

Sure, developers as a group tend not to be very good graphic designers -- and most really don't want to be. Bootstrap exists to provide developers with a default style palette so that our _new_ web apps can look good without a lot of pixel tweaking and CSS hand-wringing.

But what about our _old_ web apps? Should we retrofit Bootstrap onto them? That means ripping out much of the existing CSS and, at the very least, updating the HTML with Bootstrap-specific CSS classes. If we stop there then we're left with a mish-mash of old and new.
 
The Component World app has very specific style requirements -- it needs _exactly_ the same look and feel of the regular Tapestry documentation pages.

Well, it's decision time, and I see four distinct options:

1. Fix each CSS problem separately by adding CSS overrides in my app's CSS layout.css file.
2. Eliminate Bootstrap entirely, keeping my existing CSS settings.
3. Create a new customized bootstrap.css file (at http://twitter.github.com/bootstrap/customize.html), and figure out how to make Tapestry use it.
4. Modify Tapestry itself to have the option of backward-compatible styles (i.e. Tapestry's old default.css file).

### Option 1: Fix each CSS problem separately

Since there are only a few cosmetic problems, and my app isn't very large, I could choose to tackle each style problem separately, mostly by overriding the Bootstrap default styles by using more specific CSS rules of my own:

* To fix my heading colors (which should be dried-unicorn-blood green, not Bootstrap black), I can provide a more specific CSS rule. Instead of "h2 { color: #539126; }" I can say "body h2 { color: #539126; }".
* To fix my link colors (which should be fresh-unicorn-blood green, not blue), I can use the same trick: "body a { color: #569D2F; }". Likewise for my text sizes (h1 is 36px but should be 26px, h2 is 30px but should be 21px, etc.) and fonts.
* The &lt;label&gt; elements output by the Tapestry &lt;t:label&gt; component are, unfortunately, assigned a "display: block" rule by Bootstrap's default layout. That makes makes each label appear on its own line, destroying the layout of my Edit Entry page. To fix that, I can just add **class="form-inline"** to the &lt;t:form&gt; elements.
* The empty white bar near the top of the page is from an unwanted 20px of padding on my &lt;div class="nav"&gt; element -- because "nav" is also one of the default bootstrap class names. I can avoid this conflict merely by changing the name of my own CSS class from "nav" to "topnav".
* The &lt;select&gt; and &lt;input type="text"&gt; elements are given a fixed width of 206 pixels by the default Bootstrap stylesheet. I can negate that by providing a more specific "width: auto" CSS rule:

*layout.css (partial)*
```css
.category-menu SELECT, .category-menu INPUT {
    width: auto;
}
```

There are a few more of these, but you get the idea. If you have a large app, these tweaks can take days.

### CSS Option 2: Eliminating Bootstrap

For large existing apps, this may be the only practical option.

Tapestry includes the default bootstrap.css in its "core" stack. Although we can prevent Tapestry from serving up the Bootstrap style sheet by avoiding use of the "core" stack, that seems impractical for many apps, since many of the built-in components require it.

A better option is to create _empty_ bootstrap.css and bootstrap.js files and tell Tapestry where it is, using the SymbolConstants.BOOTSTRAP_ROOT ("tapestry.bootstrap-root") symbol.  Tapestry uses that symbol as the root path for the bootstrap.css file as well as the js/bootstrap.js JavaScript file.

*AppModule.java (partial)*
```java
configuration.add(SymbolConstants.BOOTSTRAP_ROOT, "classpath:/META-INF/assets");
```

For the above example we create the following under src/main/resources (assuming the usual Maven convention for project structure):

*Location of empty bootstrap.css and bootstrap.js files*
```
META-INF
  assets
    css
      bootstrap.css
    js
      bootstrap.js      
```

There remains a bit of a problem, however. Starting with 5.4, Tapestry no longer includes tapestry-specific CSS class names in its built-in components, substituting Bootstrap CSS class names instead. For example, the Grid component now emits &lt;table class="table table-hover table-bordered table-striped"&gt; instead of &lt;table class="t-data-grid"&gt;. So this means that, even with the bootstrap.css and bootstrap.js files disabled, many of the Tapestry built-in components will look bad without further tweaks. But for apps that don't use a lot of Tapestry built-in components, this may still be acceptable.

### CSS Option 3: Create a new customized bootstrap.css file

Alternatively, we can make a customized bootstrap.css file (using the service at http://twitter.github.com/bootstrap/customize.html), with our preferred styles, and arrange them as per option 2 above, with the same SymbolConstants.BOOTSTRAP_ROOT configuration added.

### CSS Option 4: Modify Tapestry itself

Tapestry committers _could_ modify to Tapestry so that, by default, it emits the old-style CSS class names (e.g., &lt;table class="t-data-grid"&gt;) _and_ uses the old default.css style sheet, and then only switches to using Bootstrap-based CSS class names if a certain configuration symbol is set. Since most users of Tapestry 5.4 will be those who are upgrading _existing_ apps from earlier 5.x versions, this would be the avenue of least pain for most users. It is theoretically _possible_ for that to happen by the time the final 5.4 release comes out, but so far it doesn't look likely.

CSS Option 1 is the one that makes the most sense for the Component World app, for now.

### JavaScript Fixes

The ComponentWorld Home page has a form at the top that allows you to filter by entry type and entry source, and search by entry name. The _entry type_ filter is a &lt;select&gt; element that is submitted via a JavaScript "onchange" event that calls the "fire" event on the &lt;form&gt; element:

*Index.tml (partial)*
```
<t:select t:id="entryType" value="selectedEntryType"
        model="entryTypeSelectModel" blankLabel="All Entries"
        onchange="this.form.fire(Tapestry.FORM_PROCESS_SUBMIT_EVENT)"/>
```

Although embarrassingly amateurish, this approach worked fine under Tapestry 5.3.6.  But under 5.4 it does nothing at all. Switching to a "this.form.submit()" would submit the form, but as a regular form submission. Instead, since this app uses Tapestry [zones](http://tapestry.apache.org/ajax-and-zones.html), I want to trigger Tapestry's AJAX form submission. The solution (credit/thanks to Steve Eynon here!) is to use Tapestry's new JavaScript module system based on RequireJS:

Step 1) Create a RequireJS module in a new /src/main/resources/META-INF/modules/ directory:

*entryFilter.js*  
```javascript
define(["t5/core/dom"], function(t5) {
    return function(selectClientId) {
        return t5(selectClientId).on('change', function(e) {
            var form = this.findParent("form");
            return form.trigger("submit");
        });
    };
});
```

Step 2) Initialize the JavaScript in an AfterRender method in the page's Java class:

*Index.java (partial)*  
```java
@Environmental
private JavaScriptSupport javaScriptSupport;

@InjectComponent
private Select entryType;
...
@AfterRender
public void initJavaScript() {
    javaScriptSupport.require("entryFilter").with(entryType.getClientId());
}
```

Step 3) Remove that nasty old "onchange" attribute from the &lt;t:select&gt;, leaving just this:

*Index.tml (partial)*  
```xml
<t:select t:id="entryType" value="selectedEntryType"
        model="entryTypeSelectModel" blankLabel="All Entries"/>
```

Okay, on to the next problem...

On the Admin pages the edit forms are within a zone that is initially hidden, using the **visible="false"** parameter of the &lt;t:zone&gt; component. Unfortunately, under 5.4 that "visible" parameter no longer functions (and is marked as deprecated), so now my edit forms are visible when I don't want them to be. This can be handled by putting a <t:if> around all the stuff in that should be initially hidden:

*TapestryVersions.tml (partial)*
```
    <t:zone t:id="editZone" id="editZone">
        <t:if test="showZone">
            -- editing-form-goes-here
        </t:if>
    </t:zone>
```
Then a simple `showZone` property in the corresponding class can be set to true or false depending on when the zone contents should be visible. Easy enough.

## Coming Up for Air

Okay, I have now successfully upgraded Component World from Tapestry 5.3.6 to 5.4-beta-26. Everything works pretty much as before, and it looks almost exactly the same as it used to. At this point I have an app that uses a little Bootstrap styling with my own CSS overrides.

I'm still using Prototype, because in Tapestry 5.4 it is still the default JavaScript foundation library.

We could stop here. But one of the motivators to this upgrade is so I can swap out Prototype for jQuery while keeping Component World a fairly canonical Tapestry app.

### Dumping Prototype

Now let's replace Prototype with jQuery. To do that, we set the JAVASCRIPT_INFRASTRUCTURE_PROVIDER symbol to "jquery" and turn off the SCRIPTACULOUS _trait_:

*AppModule.java (partial)*  
```java
public static void contributeApplicationDefaults(
            MappedConfiguration<String, String> configuration)
{
    ...
    configuration.add(SymbolConstants.JAVASCRIPT_INFRASTRUCTURE_PROVIDER, "jquery");
}

@Contribute(Compatibility.class)
public static void disableScriptaculous(MappedConfiguration configuration)
{
    configuration.add(Trait.SCRIPTACULOUS, false);
}
```

That's it. After restarting the app, now I'm seeing jquery.js requests in the browser instead of prototype.js.

Of course, I'm now seeing some new errors in the browser's JavaScript console:

    Uncaught TypeError: Object function Event() { [native code] } has no method 'observe' keepinview.js:7
    Uncaught TypeError: Cannot call method 'on' of null entryFilter.js:13
    Invoking t5/core/init("checkAll", {"selector":".from .t-checklist-row input","id":"checkall"}) console.js:44
    Uncaught TypeError: Property '$' of object [object Object] is not a function 

These are clearly places where my code was relying on prototype.js being present.

## Drying Off

As major upgrades go, this wasn't too bad. Most of the issues were cosmetic, and since I wanted to move away from Prototype anyway, the upgrade got me most of the way there. Now I can try out some of the many new features in Tapestry 5.4, especially the much better JavaScript support, CoffeeScript, Less, and Bootstrap. I now have a bright, shiny new version of my app -- and Tapestry -- to play with.