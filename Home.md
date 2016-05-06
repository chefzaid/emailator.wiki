Create a bulk email sender
    REST API
    Used by an Angular JS client
    takes as input:
        the required SMTP information to send the email
        the list of emails to send to separated in many ways (line feed, token...)
        an unlimited number of attachment dynamically loaded field after each addition (limit the size to 3MB)
    Offer a way to send email without having to enter the login info of an email account
        => this suggests that you will have to run a local smtp server without accounts that directly resend input emails to an external email address (gmail...)
Create an email extractor that takes as input many types of document (including images, use OCR) and extract emails from them
Create an email verification API that verifies the pattern, ping the email and see if it's still valid or not
Create an interface integrating this whole solution as steps (Extract -> Verify -> Bulk Send -> Forward)
This could be marketed with Job Search websites as a tool monetized by ads
Create an android (and other mobile platforms) app that does the same but with a native GUI
You could monetize the API by offering subscription plans for enterprise
Datamine the shit out of the input data