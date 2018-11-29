# Overview
If a project uses Bullet Train to identify their users, we actually get a lot of data that could be integrated elsewhere. This could suddenly makes us a competitor to people like Segment, as well as others. 

[Segments](Segments) could be used to turbo-charge these integrations with more interesting / powerful data. 

# Use Cases

## WebHook Integration
Allow the admin to define Webhook endpoint URLs that receive messages when users enter or exit a segment. This could then be hooked up to Zapier etc for integrations with third parties. 

## Basic MailChimp Integration
We would add a MailChimp integration. Whenever we receive a new user Identity from the client, we send that email address to MailChimp. This means that you don't need to write a MailChimp integration for your app - you get it free with Bullet Train. 

## Segmented MailChimp Integration
We would add a MailChimp integration. You would be able to map Bullet Train User Segments with MailChimp Lists. So e.g. you could have a Segment called “Power Users” for people that have logged in more than 10 times. When a person logs in for the 10th time, they are put into the Power Users segment in Bullet Train, and also sent across to MailChimp and put into the Power Users mailing list. 

## Enriching MixPanel Analytics Data
We would add a MixPanel integration. Whenever a Bullet Train user is added to a Bullet Train segment, we would find the same user in Mixpanel and add a property to that Mixpanel user with the segment that they are in. E.g. “Power Users”. You can then analyse your Mixpanel data based on different dynamic segments that are powered by Bullet Train. 


