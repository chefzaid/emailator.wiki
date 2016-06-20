# Overview
An emailing tools API + web application, offering the following services:
* Email Bulk Sender
* Email Validator
* Email Extractor
* Email Forwarder

The main motivation is that the existing solutions are desktop application, no web or mobile. Meanwhile the goal of this app is to be primarily web-based, then have a mobile app, then meet the other end with a desktop app.

# Technologies
* Architecture: Microservices + RESTful Multi Page Application
* Backend: Spring Boot + Jersey
* Frontend: AngularJS + Bootstrap
* Database: PostgreSQL
* Cloud Provider: OpenShift
* CI & QA: Jenkins + Sonar/PMD

# Future improvements
* Desktop app
* Mobile app (Android)
* Datamining and reporting

# Marketing and monetization
* Ads will support the fees for the free plan, no ads for premium plans
* The free plan is for lightweight load ( < 100 requests / day), 
* Pricing table for premium plans to support heavy load (+ 100 requests / day)
* Could be marketed with job search websites and enterprises that go into mailing campaigns

# Decisions to make
* Angular 2 or 1? Learning curve?