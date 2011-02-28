## Introduction

MvcMailer provides you with an ActionMailer style email sending NuGet Package for ASP.Net MVC 3. So, you can produce professional looking emails composed of your MVC master pages and views with ViewBag.

## Install MvcMailer NuGet Package

Open your package manager and type:

```sh
PM> install-package MvcMailer
```

You will see something like the following:

```sh
'T4Scaffolding (≥ 0.9.6)' not installed. Attempting to retrieve dependency from source...
Done.
'EFCodeFirst (≥ 0.8)' not installed. Attempting to retrieve dependency from source...
Done.
You are downloading EFCodeFirst from Microsoft, the license agreement to which is available at http://go.microsoft.com/fwlink/?LinkID=206497. Check the package for additional dependencies, which may come with their own license agreement(s). Your use of the package and dependencies constitutes your acceptance of their license agreements. If you do not accept the license agreement(s), then delete the relevant components from your device.
Successfully installed 'EFCodeFirst 0.8'.
Successfully installed 'T4Scaffolding 0.9.6'.
Successfully installed 'MvcMailer 0.9'.
Successfully added 'EFCodeFirst 0.8' to MvcMailer-Example.
Successfully added 'T4Scaffolding 0.9.6' to MvcMailer-Example.
Successfully added 'MvcMailer 0.9' to MvcMailer-Example.
```
MvcMailer is at version 0.9 at the time of writing this wiki.

## Scaffold Your Mailer
Scaffold is your one-liner friend that produces mailers, their master pages and views. Run the following command in your Package Manager console:

```sh
PM> Scaffold Mailer UserMailer Welcome,PasswordReset
```

PM> Scaffold Mailer UserMailer Welcome,PasswordReset
```

You should see the following:

```sh
Added MyScaffolder output 'Mailers\IUserMailer.cs'
Added MyScaffolder output 'Mailers\UserMailer.cs'
Added MyScaffolder output 'Views\UserMailer\_Layout.cshtml'
Added MyScaffolder output 'Views\UserMailer\Welcome.cshtml'
Added MyScaffolder output 'Views\UserMailer\PasswordReset.cshtml'
```

If you follow the output, you will see the following:

* **Mailers\IUserMailer.cs** defines your mailer interface with two methods - Welcome and PasswordReset.

* **Mailers\UserMailer.cs** is your Mailer class that implements IUserMailer and extends MailerBase. MailerBase extends ControllerBase so that your mailer is just like your controller. 

Your UserMailer already has meaningful code in it, for example look at the following Welcome() method:

```csharp
public virtual MailMessage Welcome()
{
	var mailMessage = new MailMessage{Subject = "Welcome"};

	//mailMessage.To.Add("some-email@example.com");
	//ViewBag.Data = someObject;
	PopulateBody(mailMessage, viewName: "Welcome");

	return mailMessage;
}
```
Typically, you will edit this method body and pass models to your views, as you do in your controllers. You can use ViewData, ViewBag and strongly typed Models with your views and master pages.

* **Views\UserMailer** contains your master page and email views.

Using Scaffold, you can generate as many Mailers as you want, for example:

```sh
PM> Scaffold Mailer CommentMailer CommentPosted,Liked
PM> Scaffold Mailer ReportMailer ReportProduced,ReportSent,ReportLoading
```

## Configure SMTP Client

MvcMailer already added the following smtp configuration section in your web.config file. Open web.config and you will see the following:

```xml
      <!-- Method#1: Configure smtp server credentials -->
      <smtp from="some-email@gmail.com">
        <network enableSsl="true" host="smtp.gmail.com" port="587" userName="some-email@gmail.com" password="valid-password" />
      </smtp>
```

You can use the credentials from a Gmail account or use your favorite SMTP client - just specify the values in the config file and you are good to go.

In case you want to drop the emails in a local folder, just uncomment Method 2 and comment out method 1.

```xml
      <!-- Method#2: Dump emails to a local directory -->      
      <smtp from="some-email@gmail.com" deliveryMethod="SpecifiedPickupDirectory">
            <specifiedPickupDirectory pickupDirectoryLocation="c:\temp\"/>
      </smtp>      
```

In case you are new to the .Net Mail library, this configuration is used by the System.Net.Mail and there is nothing specific to MvcMailer.

## Send Email
### Edit Your Mailer
You will edit your mailer method and pass useful data to views. For example, you can do the following:

```csharp
public virtual MailMessage Welcome()
{
	var mailMessage = new MailMessage{Subject = "Welcome to MvcMailer"};
	
	mailMessage.To.Add("sohan39@example.com");
	ViewBag.Name = "Sohan";
	PopulateBody(mailMessage, viewName: "Welcome");

	return mailMessage;
}
```

### Edit Your Master Page
Edit Views/UserMailer/_Layout.cshtml to write your email master page.
```html
<html>
	<head></head>
	<body>
          <h1>MvcMailer</h1>
          @RenderBody()
          <br />
          ---
          <br />
          Thank you!
	</body>
</html>
```
### Edit Your View
Edit Views/UserMailer/Welcome.cshtml to write your email content that goes inside the master page:

```html
Hello @ViewBag.Name:<br />
Welcome to MvcMailer and enjoy your time!<br />
```

### Send Mail from Controller
Add a Reference to IUserMailer

```csharp
using System.Web;
using System.Web.Mvc;
using MvcMailer_Example.Mailers;
using Mvc.Mailer;

namespace MvcMailer_Example.Controllers
{
    public class HomeController : Controller
    {
        private IUserMailer _userMailer = new UserMailer();
        public IUserMailer UserMailer
        {
            get{return _userMailer;}
            set{_userMailer = value;}
        }
...
```

Use the Reference to Send Email:

```csharp
public ActionResult SendWelcomeMessage()
{
     UserMailer.Welcome().Send();
     return RedirectToAction("Index");
}
```

Now, you know the basics of sending emails using MvcMailer. However, you could a lot more with MvcMailer. Keep reading if you are interested!



