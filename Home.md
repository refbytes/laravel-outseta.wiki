# Outseta for Laravel

Integrate [Outseta](http://www.outseta.com/?via=refbytes) with your Laravel Application

## What this Package Does

Installing this package allows you to integrate Outseta subscriptions with Laravel authentication and authorization.

* Registration and Login is handled through Outseta and an internal user account is created in Laravel
* A `subscribed` middleware is added allowing you to require a subscription to access protected areas of your application
* Account status and Addons are made available to use in Laravel Policies to provide features based on the subscription
* Events are triggered from Outseta webhooks that allow you to listen and perform application logic based on subscription events in Outseta