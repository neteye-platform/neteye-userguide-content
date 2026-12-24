.. _satayo-user-interface:

User Interface
~~~~~~~~~~~~~~

This page describes the parts of the |sat| user interface that work across the
entire |sat|, not just on one page: the tools in the header and the
:ref:`interface language <satayo-interface-language>`.

The header of the |sat| user interface is always visible, on every page.
Use its tools to choose which data you see, and to find your way around |sat|.

.. figure:: user-interface/img/top-bar.png

   The header of the |sat| user interface

The main menu on the left side of the header leads to the **Dashboard**, the
**Findings** and the :ref:`Tools <satayo-tools>` menu. The **Tools** menu is
shown only if you may open at least one tool.

The right side of the header contains the following tools, from left to right:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tool
     - Purpose
   * - :ref:`Time machine <satayo-time-machine>`
     - Shows your data as it was on a given day.
   * - :ref:`Organization selector <satayo-organization-selector>`
     - Shows the data of one organization or monitored domain (if selected in
       the header panel of the Dashboard), or of all your organizations if no
       filter was applied. Findings without a domain are always shown.
   * - :ref:`Search <satayo-search-findings>`
     - Searches through all findings in |sat| (once you've typed at least
       three characters).
   * - **Help and guides**
     - Opens a link to this user guide, and displays the |sat| version.
   * - :ref:`Settings <satayo-open-settings>`
     - Lists the Settings pages you can access.

.. _satayo-organization-selector:

Choose Organization and Domain
``````````````````````````````

All the data in |sat| belongs to an *organization*, and the data of an
organization is split by *monitored domain*. Use the selector in the header to
choose which data you see. It is a single button that shows the current
selection as ``organization / domain``, for example :guilabel:`BioLabs Orebro /
All domains`. When you have not narrowed the selection, it shows
:guilabel:`All organizations`. If you have access to more than one
organization, you can select:

- a single **organization**, when you want to focus on one monitored perimeter;
- a single **domain** of an organization, when you want to focus on one part of
  that perimeter;
- :guilabel:`All organizations`, when you want an aggregated overview of all the
  organizations available to you.

To change the selection:

#. Choose the selector in the header. It shows the name of the current
   selection, for example :guilabel:`All organizations`, and opens a panel with
   two columns: :guilabel:`Organizations` and :guilabel:`Domains`.
#. Optionally, type a part of the name in the search field at the top of a
   column to filter that column only. The title of each column is the
   placeholder of its search field.
#. Select an organization. The selection changes at once to that organization
   with :guilabel:`All domains`. The panel stays open, and the
   :guilabel:`Domains` column shows the domains of that organization.
#. To narrow the selection further, select one domain. To keep the whole
   organization, select :guilabel:`All domains`. To see all your organizations,
   select :guilabel:`All organizations` at the top of the first column. Each of
   these choices closes the panel.

.. figure:: user-interface/img/scope-selector-open.png

   The selector with an organization chosen, showing its domains

Press :kbd:`Esc` to clear the search field that you are using. Press it again
to close the panel without changing the selection.

The selection depends on how many organizations and domains you can access:

- If you have access to one organization only, the panel shows the
  :guilabel:`Domains` column only.
- If you have access to one domain only, the selector is not shown.

The selection applies to all the pages that show data, such as the
:ref:`Dashboard <satayo-dashboard>`, its drill-downs, the findings and the
:ref:`search <satayo-search-findings>`. It remains when you move from one page
to another. The selection is also part of the URL of the page, so you can
bookmark or share the URL to open the same view again. A link without a domain
shows all the domains of the organization.

When you select a single domain, the findings tables hide the
:guilabel:`Monitored Domain` column, because it would show the same value in
every row. In the same way, the tables hide the :guilabel:`Organization` column
when you select a single organization.

.. note::

   When the :ref:`time machine <satayo-time-machine>` is active, the panel shows
   the organizations and the domains that existed on the selected day.

.. _satayo-time-machine:

View Past Data
``````````````

The **time machine** lets you travel back in time, using the history of your
data kept by |sat|. When you select a day in the past, the pages show your
attack surface and your findings as |sat| saw them on that day.

Use the time machine to:

- check what your exposure looked like before a change, for example before an
  incident or before a remediation activity;
- compare the situation of today to what it was a week or a month ago;
- find out when a finding appeared, or when it was closed.

The time machine will not change your data. You can use it as many times as
you want, and you can leave it at any time.

Open the Time Machine
'''''''''''''''''''''

Select the :guilabel:`Time machine` button in the header, which will open a
panel containing:

- **Quick select**: the buttons :guilabel:`1 week`, :guilabel:`2 weeks`,
  :guilabel:`3 weeks` and :guilabel:`1 month` go back by that period from today.
- **Select a date**: a field in which you type a date (``dd/mm/yyyy``) or pick
  a day in a calendar.
- **Recent dates**: the days that you have used previously. Select one to use
  it again. This list appears only after you have used the time machine at
  least once.

Travel to a Day in the Past
'''''''''''''''''''''''''''

Select one of the **Quick select** buttons to go back by a fixed period. To
choose any other day, pick it in the date field and select :guilabel:`Save`.

.. figure:: user-interface/img/time-machine-calendar.png

   Choosing a day in the calendar

You can select any day up to yesterday. There is no limit for past dates, but
|sat| has data only from the time when it started to monitor your
organization. To see the data for today,
:ref:`leave the time machine <satayo-time-machine-leave>`.

.. note::

   |sat| shows the data as it was at the **end** of the selected day
   (23:59:59), in the time zone of your browser.

Know That the Time Machine Is Active
''''''''''''''''''''''''''''''''''''

When the time machine is active, the header shows it in two ways:

- the button changes to :guilabel:`Time traveling to` and the selected date, and
  it is highlighted with a glow;
- a notice :guilabel:`Time machine is active` appears next to it. Select the
  **x** icon to dismiss the notice. The button stays as it is, so you always see
  that you are looking at the past.

.. figure:: user-interface/img/time-machine-active.png

   The header when the time machine is active

.. warning::

   While the time machine is active, the numbers on the pages are **not** the
   current ones. Before you make a decision, check the date in the header.

Change the Day
''''''''''''''

Open the time machine again and choose another day. The tables go back to the
first page when the date changes.

.. _satayo-time-machine-leave:

Leave the Time Machine
''''''''''''''''''''''

Select the :guilabel:`Time traveling to` button, and then select
:guilabel:`Clear`. The pages show the current data again.

.. figure:: user-interface/img/time-machine-save-clear.png

   The :guilabel:`Save` and :guilabel:`Clear` buttons

What Changes with the Time Machine
''''''''''''''''''''''''''''''''''

The date applies to all the pages that show your data. This includes the
:ref:`Dashboard <satayo-dashboard>` panels, the findings and their details, and
the tickets.

The following rules apply:

- **Organizations.** The :ref:`organization selector <satayo-organization-selector>`
  shows the organizations that existed on the selected day. If the
  organization that you selected did not exist yet, |sat| automatically
  selects :guilabel:`All organizations`. A finding of an organization that did
  not exist yet will not be shown.
- **Domains.** The selector shows the domains that you could access on the
  selected day. If the domain that you selected is not in that list, |sat|
  shows all the domains of the organization.
- **Your access.** The time machine uses your **current** permissions. It never
  gives you access to more data than you have today. If an access was removed
  after the selected day, you will not see that data.
- **Settings and tools.** The :ref:`Settings <satayo-settings>` pages and the
  :ref:`Exposure mapping <satayo-exposure-mapping>` and
  :ref:`Vulnerability exposure <satayo-vulnerability-exposure>` tools always
  show the current data, and the time machine is not available on them. The
  selected date stays active, and it applies again when you return to a page
  with data.
- **Reference data.** The CVE catalog and the
  :ref:`exposure mappings <satayo-mappings-on-findings>` have no history. Even
  on a past finding, the mappings describe the current configuration.

.. tip::

   The date is part of the URL of the page. Copy the URL to give a colleague
   the same view of the same day. The date also stays when you move between
   pages and when you reload the page.

.. _satayo-search-findings:

Search Findings
```````````````

Use the search in the header to find all the findings that match a value,
without opening the **Findings** page first. The search looks through all
findings in |sat|.

Select the **Search** icon in the header, or press :kbd:`Ctrl` + :kbd:`Shift` +
:kbd:`F`, and type at least three characters. The search shows a list of the
matching findings, with the matching value and the type of each finding.

Select :guilabel:`Show all` to see all the matching findings on the
**Findings** page, or select one finding to open it there with its details
already shown. Press :kbd:`Esc` to close the search.

.. _satayo-open-settings:

Open Settings
`````````````

Select the :guilabel:`Settings` gear icon in the header and choose a page.
If you do not see the icon, you do not have access to :ref:`satayo-settings`.

.. _satayo-interface-language:

Interface Language
``````````````````

The |sat| user interface is available in the following languages:

- English
- Italian
- German

|sat| automatically uses the language set in your web browser. If your browser
language is not supported, the interface defaults to English.
