# Maintenance logs

Kept logs about administrative actions and server patches. Should be dated.

- 10/5/26:
    - Added maintenance logs
    - Disabled the apache server on the Lally server, since it was hosting on http,
confusing browsers. Now browsers should choose the correct port when they see https not available.
- 10/13/26
    - Changed the autorefresh config so that the Yahoo News feed is auto updated, and removed the deprecated RPIEvents feed from the autorefresh config. Then restarted the system service.
- 10/22/26
    - Installed new (non self-signed) certificates. They are set to expire in a month according to the signer, but they appear to be valid (to my browser) for 6 months. Also added scripts in secrets/ to make the process of [certificate renewal](certificate_renewal_process.md) easier.