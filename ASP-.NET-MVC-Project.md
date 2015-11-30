## What changes are made?
Changes made are documented below

#### Controller
A new controller named WLService is added.

#### View
After creating the controller, view is created for the controller: Views/WLService

#### How to allow loading our script?
Add a section in the View cshtml file,

    @section scripts {
        <script type="text/javascript" src="@Url.Content("~/Scripts/yt_qos/main.js")"></script>
    }
This is for debug build though.

#### Notes
No change was made on `~/Shared/_Layout.cshtml` It already had a line that already allowed including scripts using section scripts which looks like this,

    </div>

    @Scripts.Render("~/bundles/jquery")
    @Scripts.Render("~/bundles/bootstrap")
    @RenderSection("scripts", required: false)

### Release Build
For release build we change `~/App_Start/BundleConfig.cs`,

    bundles.Add(new ScriptBundle("~/bundles/yt_qos").Include("~/Scripts/yt_qos/main.js"));

Also we change View's chtml file to include this bundle,

    @section scripts {
        @Scripts.Render("~/bundles/yt_qos")
    }
