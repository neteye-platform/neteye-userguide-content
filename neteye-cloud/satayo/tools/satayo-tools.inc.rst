.. _satayo-tools:

Tools
~~~~~

The **Tools** menu in the header of the |sat| web interface groups the
pages that help you investigate and enrich your findings. The menu lists only
the tools that you may open, and it is not shown if you may open none of
them.

* :ref:`Exposure mapping <satayo-exposure-mapping>`: Record which internal
  hosts and ports sit behind each public IP address of your organizations,
  and check which public addresses still need a mapping.
* :ref:`Vulnerability exposure <satayo-vulnerability-exposure>`: See the
  vulnerabilities and CVEs on your internal IP addresses, and which of these
  addresses can be reached from the internet.
* :ref:`Pivot exploration <satayo-pivot-exploration>`: Chain steps to explore
  your findings on a canvas. This is an
  :ref:`experimental feature <satayo-experimental-features>` that you need to
  turn on first.

Both Exposure mapping and Vulnerability exposure always show the current
data. The :ref:`time machine <satayo-time-machine>` is not available on these
pages: the selected date stays active and applies again when you return to a
page with data.
