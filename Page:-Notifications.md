[Draft]

Notification features grants users the ability to receive and view notifications as well as set its read status.


# Notification Features
Notification Bell Icon
Notification Page
Notification Services


# Notification Bell Icon
Notification **Bell Icon** 🔔 provides a visual alert to tell users if projects have been updated as well as providing quick access to all notification related functionality

Upon clicking the bell icon, a drop down view will be displayed
![Notification Bell Dropdown](https://ibb.co/vZmMnw7)


# Notification Page
Notification **Page** lets users view all their notifications with a full description

![Notification Page](https://ibb.co/zNYmzVc)

# Notification Services



Skeleton to be added:
getAllNotification returns all the notifications of the specified user.
getNotificationPage returns the request page of notifications regardless or read status.
patchReadNotification allows users to mark their unread notification as read.
getNextPage loads the next page when the 'load-more' div moves on screen.
scroll determine if the 'load-more' div is on screen and loads next page.
noticeCount retrieve all the notification relating to the active user and count the number of unread notification.