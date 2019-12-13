Notification features grants users the ability to receive and view notifications as well as set its read status.


# Notification Features
* Notification Bell Icon

* Notification Page

* Notification Services


# Notification Bell Icon
Notification **Bell Icon** 🔔 provides a visual alert to tell users if projects have been updated as well as providing quick access to all notification related functionality

Upon clicking the bell icon, a drop down view of 5 latest notifications will be displayed along with timestamp and "read/unread symbol"
![Notification Bell Dropdown](https://i.ibb.co/RzPJwvx/not1.png)

Clicking on any of the notifications will route user to the project page

**Bell icon** will display notification count and if it is count is 10 or larger it will display "9+"

**Mark All As Read** will mark all notifications as "read"

**See All** will route user to Notification Page

# Notification Page
Notification **Page** lets users view all their notifications with a full description

Clicking on any of the notifications will route user to the project page

![Notification Page](https://i.ibb.co/0QSnxyN/not2.png)



# Notification Services
Are service to handle all the requests sent and information received regarding project notifications so that components can display those notifications accurately.

### getAllNotification() 
returns all the notifications of the specified user.

### getNotificationPage() 
returns the request page of notifications regardless or read status.

### patchReadNotification() 
allows users to mark their unread notification as read.

### getNextPage() 
loads the next page when the 'load-more' div moves on screen.

### scroll()
determine if the 'load-more' div is on screen and loads next page.

### noticeCount() 
retrieve all the notification relating to the active user and count the number of unread notification.

