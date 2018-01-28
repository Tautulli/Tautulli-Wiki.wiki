# Overview

Tautulli allows you to define conditions that determine whether or not your Notifications will actually be sent.

## Single conditions

The simplest use case is a single condition, allowing you to do things like not show Recently Added notifications for a specific library, or watched notifications for a specific user.

### Excluding a specific user
![image](https://user-images.githubusercontent.com/427137/35487696-724ff496-0433-11e8-9e9a-9fe89b281c9b.png)

### Excluding a specific Library

![image](https://user-images.githubusercontent.com/427137/35487719-b62c386e-0433-11e8-94c9-171a8daefee8.png)

## Combining conditions

When you want to bring in _multiple_ conditions things get slightly more complex as this may not work as you are expecting.

### ✔️
This is how you must set up the conditions to exclude multiple users:
![image](https://user-images.githubusercontent.com/427137/35487768-1c7714c2-0434-11e8-8afa-e4f73049d488.png)

### ❌
If you attempt to set it up like this, it will _not_ work:
![image](https://user-images.githubusercontent.com/427137/35487786-518f1e98-0434-11e8-9c79-1586c5b12164.png)
This is because the sub-conditions are `OR`ed together, meaning if the username is `alice` it fails the first condition, but since it _isn't_ `bob`, the overall check still passes so it will always allow the notification to be sent.

### Custom Condition Logic

By default Tautulli uses `AND` to combine multiple conditions together, meaning that all conditions must evaluate to true in order for the notification to send. If you need more complex logic than that you can customize this in the _Condition Logic_ setting.

## Conditions and Triggers

Conditions apply to the entire notification agent, this means that if you want to have some Triggers have one condition (Recently Added limited by library) and other Triggers limited by a different condition (Watched wasn't a specific user) you need to add different Notification Agents for the different triggers. Tautulli makes this simple to setup by providing a <kbd>Duplicate</kbd> button on each Notification Agent's dialog.

### ⚠️ Available properties

Note: Not all properties apply to all triggers!

If you open the list of parameter descriptions the sections will tell you when the properties are available for conditions, but there is nothing in the interface that will prevent you from setting things up incorrectly!

For example, the `{username}` property is only available for things related to a Stream such as the Watched or Playback triggers. It is _not_ available for things that have no stream details, such as the Recently Added trigger. If you set up a condition using a property that isn't available it's likely your notifications won't ever send!