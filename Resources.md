Visual Studio can be downloaded here: https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=15#  
Jetbrains Student account (https://www.jetbrains.com/student/)   
Installing ReSharper (https://www.jetbrains.com/resharper/)  
  
Guide on learning C#: https://docs.microsoft.com/en-us/dotnet/csharp/  
Series of (very) short courses that introduce web development: https://www.codecademy.com/learn/paths/web-development  
Introduction on the framework we're using, ASP.NET Core: https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.1  
Bootstrap introduction here: https://getbootstrap.com/docs/4.1/getting-started/introduction/  
Here is a jQuery guide: https://learn.jquery.com/  
Additionally, Bootstrap uses Popper.js. Here is a Popper.js guide: https://popper.js.org/  
  
We will host our application on Amazon Web Services. Here is an overview of AWS: https://aws.amazon.com/whitepapers/overview-of-amazon-web-services/  
  
The AWS Toolkit for Visual Studio is a Visual Studio extension for interacting with AWS resources. You can download the AWS Toolkit for Visual Studio here: https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.AWSToolkitforVisualStudio2017&refid=gs_card  
  
AWS Elastic Beanstalk to host our web application. Here is an Elastic Beanstalk guide: https://aws.amazon.com/getting-started/projects/host-net-web-app/?trk=gs_card  
  
Users' chat bots will be turned into AWS Lambda functions that process and respond to user requests. Here is a guide on AWS Lambda: https://aws.amazon.com/getting-started/tutorials/run-serverless-code/?trk=gs_card  
  
Our database will be a SQL Server database, and will be hosted on AWS Relational Database Service. Here is an overview of AWS Database Services: https://www.aws.training/learningobject/video?id=16205&trk=gs_card  
Here is a guide to using RDS to create a SQL Server database: https://aws.amazon.com/getting-started/tutorials/create-microsoft-sql-db/?trk=gs_card  
  
Here is an introduction to Vue.js: https://vuejs.org/v2/guide/  
Here is an introduction to using Vue.js to make an API request and use/display the response: https://vuejs.org/v2/cookbook/using-axios-to-consume-apis.html  
  
Miniconda (https://conda.io/miniconda.html), but one could use the standard installation of Python as well (https://www.python.org/download/releases/2.7.8/https://www.python.org/download/releases/2.7.8/).  
  
Blockly is a Node.js application. To work with it (and download/install libraries from npm) you need to install Node.js: https://nodejs.org/en/  
  
To extend our existing project, we need to find services that can be configured to send us a web request when they receive a message from a user. We can then use AWS API Gateway to direct those web requests to our Lambda functions, which can process and respond to user's messages.  
  
There are many services where this is possible. Facebook Messenger is one: https://developers.facebook.com/docs/messenger-platform/getting-started/webhook-setup  
Slack can also be interacted with in this way: https://api.slack.com/events-api  
  
Reddit bots could be made by mentions (https://www.reddit.com/r/redditdev/comments/2rnzkd/attn_bot_maintainers_username_mentions_for/) or direct messages (https://www.reddit.com/dev/api/).  
  
Twitter mentions and direct messages and be responded to with the Account Activity API: https://developer.twitter.com/en/docs/accounts-and-users/subscribe-account-activity/guides/getting-started-with-webhooks  
  
Email can be responded to with the SendGrid inbound email parse API:  https://sendgrid.com/docs/API_Reference/Parse_Webhook/inbound_email.html  
  
The SendGrid one may be a little involved, because it involves registering a domain and pointing it at SendGrid's email server.  