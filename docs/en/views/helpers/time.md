---
title: "Time"
description: "Format dates and times in views: use TimeHelper to display localized timestamps, relative times, and date formatting in templates."
---

# Time

`class` Cake\\View\\Helper\\**TimeHelper**(View $view, array $config = [])

The TimeHelper allows for the quick processing of time related information.
The TimeHelper has two main tasks that it can perform:

1. It can format time strings.
2. It can test time.

## Using the Helper

A common use of the TimeHelper is to offset the date and time to match a
user's time zone. Lets use a forum as an example. Your forum has many users who
may post messages at any time from any part of the world. A way to
manage the time is to save all dates and times as GMT+0 or UTC. Uncomment the
line `date_default_timezone_set('UTC');` in **config/bootstrap.php** to ensure
your application's time zone is set to GMT+0.

Next add a time zone field to your users table and make the necessary
modifications to allow your users to set their time zone. Now that we know
the time zone of the logged in user we can correct the date and time on our
posts using the TimeHelper:

```php
echo $this->Time->format(
    $post->created,
    \IntlDateFormatter::FULL,
    false,
    $user->time_zone,
);
```

For example, suppose `$post->created` is `2011-08-22 23:53:00` UTC. With the
`en_US` locale, a user in `UTC` sees Monday, August 22, 2011 at 11:53:00 PM.
A user in `America/Vancouver` sees the same post at 4:53:00 PM that day,
when daylight saving time is in effect. The exact wording depends on the
locale and ICU version.

Most of TimeHelper's features are intended as backwards compatible interfaces
for applications that are upgrading from older versions of CakePHP.
By default, the ORM returns `Cake\I18n\DateTime` instances for `timestamp`
and `datetime` columns. You can also format `$post->created` directly using
[Cake\I18n\DateTime::i18nFormat()](https://api.cakephp.org/5.x/class-Cake.I18n.DateTime.html#i18nFormat()).
