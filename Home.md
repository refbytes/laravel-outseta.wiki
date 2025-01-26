# What is Outseta?

[Outseta](http://www.outseta.com/?via=laravel) allows you to manage your business from behind a single login instead of relying on handful of loosely integrated and fractionally used software tools.

# Outseta for Laravel

Integrate [Outseta](http://www.outseta.com/?via=laravel) with your Laravel Application

<iframe width="560" height="315" src="https://www.youtube.com/embed/el3TvMVsRR8?si=uz8dDbn4q8yo8V0s" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

> [!NOTE]
> If you don't already have an account, you can register for a an [Outseta account](http://www.outseta.com/?via=laravel). This is an affiliate link that helps me keep the lights on.

## What this Package Does

Installing this package allows you to integrate Outseta subscriptions with Laravel authentication and authorization.

* Registration and Login is handled through Outseta's Embeds or popups. In internal user account is created in your Laravel database when a user starts a trial or subscribes to a plan.
* An `outseta` middleware is added allowing you to require a subscription to access protected areas of your application.
* Account status and Add-ons are made available to use in Laravel Policies to provide features based on the subscription.
* Events are triggered from Outseta webhooks that allow you to listen and perform application logic based on subscription events in Outseta.

## What this Package Doesn't Do

This package does not replace the awesome functionality in the Outseta Admin or the Auth Embeds.