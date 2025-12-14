Debug logging is a useful tool for troubleshooting and diagnosing issues. When enabled, it provides more detailed insight into the communication between Home Assistant and the external service, making it easier to identify and resolve potential problems. This page explains how to enable and disable debug logging for the Volkswagen Connect integration in Home Assistant.

## Prerequisites

Before enabling debug logging, make sure you have:

1. **Home Assistant installed and running** on your system.
2. **Volkswagen Connect v5.3.4 or newer** installed.

## Enabling Debug Logging

Follow these steps to enable debug logging in Home Assistant:

1. **Open Integration Settings:** Log in to your Home Assistant dashboard and navigate to **Settings → Devices & Services**.
2. **Find the Integration:** Locate the `Volkswagen WeConnect` integration.
3. **Enable Debug Logging:** Click the three-dot menu in the top-right corner of the integration card and select **Enable debug logging**.

<img width="1100" height="240" alt="Screenshot 2025-12-14 at 13 38 11" src="https://github.com/user-attachments/assets/7d4edbd2-8b7f-4cb9-b3db-06643d40af90" />

4. **Review Logs:** Check the Home Assistant logs for debug messages related to `volkswagencarnet`.

## Disabling Debug Logging

Once troubleshooting is complete, it’s recommended to disable debug logging to avoid unnecessary log output. To do so, return to the integration page and turn off debug logging using the same menu.

<img width="1037" height="393" alt="Screenshot 2025-12-14 at 13 45 42" src="https://github.com/user-attachments/assets/703a6fd6-bc3e-4113-84ef-b1879d3f233c" />