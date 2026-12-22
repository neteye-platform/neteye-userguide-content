
.. _cloud-session-management:

Sessions and Timeouts
~~~~~~~~~~~~~~~~~~~~~

After you log in, |nec| keeps you signed in through a **session**, so that
you do not need to authenticate again on every page. This chapter explains
how long a session stays valid and what to expect when it ends.

Login to |nec| runs through the authentication broker described in
:ref:`authentication-via-idp`, which can be connected to your own Identity
Provider (IdP), for example
:ref:`Microsoft Entra ID <authentication-via-microsoft-entra-id>`.
The |nec| session and the session at your IdP behave independently of each
other, as described in :ref:`cloud-session-idp`.


Multiple Sessions
-----------------

You can be logged in to |nec| several times at once, for example from
different workstations or from different browsers.

Each session is independent:

* Logging out of |nec| on one workstation or browser ends **only that
  session**. Your other sessions stay active.
* Closing a browser tab with an active session does **not** log you out.
  The idle session lasts for 2 hours (see :ref:`cloud-session-duration`).

.. note::

   Whether all running sessions should end when you log out of one of them is
   decided during onboarding. See :ref:`cloud-session-configuration`.


.. _cloud-session-duration:

How Long a Session Stays Valid
------------------------------

Two limits apply to every session:

.. list-table::
   :widths: 25 15 60
   :header-rows: 1

   * - Limit
     - Duration
     - Description
   * - Idle timeout
     - 2 hours
     - The session ends after 2 hours without activity.
   * - Absolute timeout
     - 7 days
     - A session with ongoing activity ends 7 days after login.

When a session expires, whether because it was idle or because it reached the
absolute timeout, you are redirected to the login page.
**No warning is shown beforehand.**

Auto-refreshing dashboards count as activity and therefore extend the session,
up to the absolute timeout of 7 days.

The **Remember me** option on the login page does **not** change session
behavior. If selected, it only suggests your username the next time you log in.


.. _cloud-session-idp:

Sessions and Your Identity Provider
-----------------------------------

The session in |nec| and the session at your Identity Provider are
independent of each other:

* If your session at the IdP expires, you **stay logged in** to |nec| until
  the |nec| session reaches one of its own limits.
* After a |nec| session has expired, logging in again without any user input
  is possible as long as a session at your IdP still exists.


Single Sign-On for Support Tickets
----------------------------------

Single sign-on (SSO) for the Atlassian support ticketing system is connected
to |nec|. Once you are logged in to |nec|, Atlassian uses it as its Identity
Provider.


.. _cloud-session-configuration:

Changing Session Behavior
-------------------------

Customers cannot configure session behavior. To request a change, open a
ticket through the
`NetEye.Cloud service request process
<https://siwuerthphoenix.atlassian.net/servicedesk/customer/portal/13/group/34/create/188>`_.

The only decision you can make yourself, during onboarding, is the logout
behavior when multiple sessions are running: whether logging out of one
session should also end all your other running sessions.
