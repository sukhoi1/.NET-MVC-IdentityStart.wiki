Adding Identity To An Empty Mvc Project, steps:

1. Adding identity packages;
   * Install-Package Microsoft.AspNet.Identity.EntityFramework -Version 2.0.0.0
   * Install-Package Microsoft.AspNet.Identity.OWIN -Version 2.0.0.0
   * Install-Package Microsoft.Owin.Host.SystemWeb -Version 2.1.0.0
   * Update-Package Microsoft.AspNet.Identity.OWIN -Reinstall
   * (+) Install-Package EntityFramework -Version 6.0.0.0
   * (+) Install-Package Microsoft.AspNet.Identity.Core -Version 1.0.0.0
   * (+) Install-Package Microsoft.Web.Infrastructure
   * (+) Install-Package Microsoft.ApplicationInsights (which loads a ton of other assemblies)
   * How to get the right versions for these libraries?
   * Is it possible to drop OWIN support (will it work in that case)?
   * Social login set up. How to configure it?
   * Should I add the Visual Studio 2015 .vs folder to source control? No.

2. Update web.config:
   * connection string;
   * owin:AppStartup;

...


