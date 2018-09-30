## What is the Google Analytics Autotracker?  

In the words of the project owners, "It provides default tracking for the interactions most people care about, and it provides several convenience features (e.g. declarative event tracking) to make it easier than ever to understand how people are interacting with your site."  

Learn more about this project at [the Autotracker project home](https://github.com/googleanalytics/autotrack/blob/master/README.md)  

## How do you use the Google Analytics Autotrack Javascript Library extension?  

It's simple:  

1. Install it into DNN like you would any other extension.  
2. (Only if necessary) Update Google Analytics in DNN to use the Universal Analytics:  
  - [When using DNN 9.xx](https://upendoventures.com/Blog/adding-universal-google-analytics-to-dnn-9-1)  
  - [When using earlier versions of DNN](https://hotcakescommerce.zendesk.com/hc/en-us/articles/208090386-How-to-update-your-Google-tracking-script-to-be-the-latest-version)  
3. Update your Google Analytics script (SiteAnalytics.config) [using the Configuration Manager](https://www.youtube.com/watch?v=uxkuoBTQBpk&t=35s&list=PLojRGd54eWTiK-0y8o5EBYVcCY2yzhTZk&index=11) to [use the plugins you desire](https://github.com/googleanalytics/autotrack/blob/master/README.md#plugins).  
4. Save your updates.  
5. Add a reference to this library using your preferred method (there are more than the 2 listed below):  
  - Add it to your theme using CRM markup:  
`<%@ Register TagPrefix="dnn" TagName="JavaScriptLibraryInclude" Src="~/admin/Skins/JavaScriptLibraryInclude.ascx" %>`  
`<dnn:JavaScriptLibraryInclude runat="server" Name="GoogleAnalytics-Autotrack" />`  
  - Add it programmatically in a theme or module using CRM in code-behind:  
`using DotNetNuke.Framework.JavaScriptLibraries;`  
`JavaScript.RequestRegistration("GoogleAnalytics-Autotrack");`  
6. Check your GA dashboard in 24 hours to see the new data being tracked.  