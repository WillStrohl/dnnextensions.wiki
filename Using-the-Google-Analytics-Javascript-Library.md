How do you use the Google Analytics Autotrack Javascript Library extension?  It's simple:  

1. Install it into DNN like you would any other extension.  
2. (Only if necessary) Update Google Analytics in DNN to use the Universal Analytics:  
  - [When using DNN 9.xx](https://upendoventures.com/Blog/adding-universal-google-analytics-to-dnn-9-1)  
  - [When using earlier versions of DNN](https://hotcakescommerce.zendesk.com/hc/en-us/articles/208090386-How-to-update-your-Google-tracking-script-to-be-the-latest-version)  
3. Update your Google Analytics script (SiteAnalytics.config) [using the Configuration Manager](https://www.youtube.com/watch?v=uxkuoBTQBpk&t=35s&list=PLojRGd54eWTiK-0y8o5EBYVcCY2yzhTZk&index=11) to [use the plugins you desire](https://github.com/googleanalytics/autotrack/blob/master/README.md#plugins).  
4. Save your updates.  
5. Add a reference to this library using your preferred method (there are more than 1 listed below).  
  - Add it to your theme using CRM markup  
`<%@ Register TagPrefix="dnn" Namespace="DotNetNuke.Web.Client.ClientResourceManagement" Assembly="DotNetNuke.Web.Client" %>`  
`<dnn:DnnJsInclude ID="GAAutotrack" Name="GoogleAnalytics-Autotrack" runat="server" />`  
  - Add it programmatically in a theme or module using CRM in code-behind  
`using DotNetNuke.Framework.JavaScriptLibraries;`  
`JavaScript.RequestRegistration("GoogleAnalytics-Autotrack");`  
6. Check your GA dashboard in 24 hours to see the new data being tracked.  