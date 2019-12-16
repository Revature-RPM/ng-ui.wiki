This feature allows a user to know if they have new notifications, to view their notifications, and to route to the project a notification is connected to.


# Notification Features
* Notification Bell Icon

* Notification Page

* Notification Service


# Notification Bell Icon
The Notification Bell Icon 🔔 provides a visual alert to tell users if projects have been updated as well as providing quick access to all notification related functionality.

The number of unread notifications is counted and displayed next to the bell and in the drop down view. If that count is greater than 9, the bell count will be set to "9+".

Upon clicking the bell icon, the user sees a drop down view of all unread notifications, and up to five read notifications. The read notifications are displayed if there are less than five read notifications, and bring the total displayed notification count to five.
Each notification item has the title of the notification, a brief description, the time since the notification was generated, and an envelope icon to indicate read/unread status. 

![Notification Bell Dropdown](https://i.ibb.co/RzPJwvx/not1.png)

Clicking on any of the notifications routes user to the project page that corresponds to that notification, and if the notification is unread, sends a patch request marking that notification as read.

**Mark All As Read** marks all the unread notifications as "read", and reduce the display to the most recent five notifications.

**See All** routes the user to the Notification Page where they can see all their notifications.

# Notification Page
The Notification Page lets users view all their notifications, with each notification here displaying its title, date of creation, and a full description. These notifications are also marked with the envelope icon indication read/unread status.

Clicking on any of the notifications routes user to the project page that corresponds to that notification, and if the notification is unread, sends a patch request marking that notification as read.

The notifications are displayed by pagination, with the next page loaded when the user scrolls to the bottom of the screen.

![Notification Page](https://i.ibb.co/0QSnxyN/not2.png)



# Notification Service
The Notification service provides the communication with the microservice regarding the notifications. It contains three function for receiving and sending data:

### getAllNotification(userID) 
Requests all unread (and potentially up to five read) notifications of the user.

### getNotificationPage(userID, page number) 
Requests the specified page of notifications of the user.

### patchReadNotification(userID, notificationID) 
Marks the given notification as read.
