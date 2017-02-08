# Overview
An Email Marketing Platform (API + web app), offering the following services:
* Email Bulk Sender: Send the same email body to many email addresses individually (no CC/BCC)
* Email Validator: Check if email addresses are valid and they are working correctly
* Email Extractor: Extract email addresses from files using patterns and OCR (txt, docx, xslx, pdf, jpg, png)
* Email Forwarder: We provide you with our own SMTP server and virtual inbox that only forwards to your actual inbox (useful for security, if you don't trust us with your email password)


The above order is for priority of development. However, the final workflow's steps will be:

Extractor -> Validator -> Bulk Sender -> Forwarder

The main motivation is that the existing solutions are desktop application, no web or mobile. Meanwhile the goal of this app is to be primarily web-based, then have a mobile app, then meet the other end with a desktop app.

# Technologies
* Architecture: Microservices + RESTful Single Page Application
* Backend: Spring Boot
* Frontend: AngularJS 1.x + Bootstrap 3.x
* Database: PostgreSQL 9.4
* Cloud Provider: OpenShift
* CI & QA: Jenkins + Sonar/PMD

# Debate
* AngularJS 1.x is considered obsolete now. Rather do a study between Angular2, Vue, and Aurelia
* Aurelia: more AngularJS 1 like, simple
* Vue: seems like a good alternative to Angular2
* Angular2: changes too fast, wth now switching to semantic versioning and releasing Angular4 is 6 months or so. Plus, most tutorial use NPM/Node for managing Angular2 dependencies, I hate that, I want to manage them in the most simple manner, no need for a dependency manager.
* My vote goes to Aurelia for now, may switch to Vue by after.

# Future improvements
* Mobile app (Android)
* Desktop app
* Newsletters and subscribers management
* Datamining and reporting
* Dashboard and statistics

# Marketing
* Could be marketed with job search websites and enterprises that do mailing campaigns
* Check: https://dzone.com/articles/20-ways-to-quickly-promote-a-mobile-app

# Monetization
* At first it should be all free, until it gains momentum (say a thousand permanent users)
* Ads will support the fees for the free plan, no ads for premium plans
* The free plan is for lightweight load (less than 100 requests / day)
* Pricing table for premium plans to support heavy load (more than 100 requests / day)

# Existing solutions
* MailChimp
* AWeber

# Status
* No development has been made to this project since the first July 2016, due to lack of time and lack of faith in its utility. Especially with MailChimp beating the market.
* Project was started on May 2016, with some 3 hours per week were allocated to it, so in total only 24 hours were actually spent on it.
