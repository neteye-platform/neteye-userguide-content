Scheduled Downtime
~~~~~~~~~~~~~~~~~~

Monitoring hosts or services is what lets us know when they go down or stop
working, so we can then quickly restart them. In general this *downtime* is a
problem that should be avoided.

But purposefully planning to take a system down for a brief period ahead of
time (scheduled downtime) has a number of advantages:

* It gives you a chance to regularly apply security patches and other updates
* Using that time for maintenance can help prevent unpredictable, unscheduled
  downtime that can require even more time to fix
* You can pick a time that's good for the majority of users and admins, when no
  one will notice the system is down, like low traffic periods or late at night
* By announcing downtime in advance, users will know that the system will be
  down at a particular time, so they won't send complaints or large numbers of
  Support tickets

When you prepare a downtime announcement to send to users and admins, you'll
need to know:

* When the period begins and ends (and thus its length)
* What systems are affected
* Which services on those systems will be affected
* Who needs to be notified


Using Downtime in |nec|
```````````````````````

To see downtime periods currently in effect, go to the left-side menu to
**Overview > Downtime**:

.. _figure-nec-see-current-downtime:

.. figure:: /neteye-cloud/monitoring/img/see-current-downtime.png
   :alt: See scheduled downtimes currently in effect

   Seeing scheduled downtimes that are currently in effect

If you're at a host or service details panel, you can click on the
**Downtime** action to schedule downtime for that particular host or service.
It will open a mini-form inline where you can insert the necessary information
without leaving the details panel.

.. _figure-nec-add-new-downtime:

.. figure:: /neteye-cloud/monitoring/img/add-new-downtime.png
   :alt: Adding a new scheduled downtime

   Adding a new scheduled downtime from a Host Details view

You can also schedule downtime for multiple hosts or services in a list
by using the ``Shift`` key (to select a range) or the ``Control`` key (to add
or remove individual items).

.. note:: Icinga 2 `allows for <https://icinga.com/docs/icinga-2/latest/doc/08-advanced-topics/#downtimes>`__
   *flexible downtime* where you create a window within which a downtime can
   occur, *recurring downtime* where you can define a
   `TimePeriod <https://icinga.com/docs/icinga-2/latest/doc/08-advanced-topics/#time-periods>`__
   range, and *triggered downtime* where one downtime initiates one or more
   others when it starts, so that multiple downtimes for a single monitored
   object overlap automatically.


Downtime and Notifications
``````````````````````````

Before a notification is sent out because a host is down or a service is
in a critical state, |nec| first checks whether that host/service is in
scheduled downtime.

If it is, the notification is not sent, because the purpose of
notifications is to alert administrators that the host/service is
*unexpectedly* down, whereas with scheduled downtime everyone has been
given advance notice.
