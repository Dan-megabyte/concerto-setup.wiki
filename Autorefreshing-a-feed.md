# Making feeds auto-refresh

This is a guide to configuring the auto refresh script to add or remove
a feed from being auto refreshed.

## Adding a feed to auto-refresh

1. Make a feed. To be eligible for autorefresh, it needs to be either
an RSS Feed or a Remote Feed.
Make sure to keep note of which it was, since you'll need to know that later.

2. Open the feed menu, by clicking on the "View" button on the "Feeds" screen.
<img width="3840" alt="Shows the steps to get to a feed's menu" src="https://github.com/user-attachments/assets/92364d2f-e210-4f4f-9454-9fcaa591653f" />

3. Once you are on the feed screen, make note of the URL, specifically
on the number at the very end. This is the `feed_id`, and it is crucial to
keep this number for later.
<img width="3541" alt="Shows how to get the feed's url" src="https://github.com/user-attachments/assets/e93e74f4-bb9f-4deb-90d5-df3965c9fbd4" />

4. Now that you know both the feed type and the feed id, you should
log on to the backend server as the concerto admin account. Then,
edit the file `~/autorefresh/.env` as the concerto admin user.
```bash
ssh <concerto-admin>@<backend-server-domain/ip>
nano ~/autorefresh/.env
```

5. Add the feed id to the `FEED_NUMBERS` or `RSS_FEED_NUMBERS` if you
are trying to set a Remote Feed or a RSS Feed to auto-update.
For example, to add an RSS Feed with `feed_id` 3, the line containing the following:
```text
RSS_FEED_NUMBERS=2
```
Should be changed to be:
```text
RSS_FEED_NUMBERS=2,3
```

6. Close the file (if you are using `nano` as suggested above,
simply do `ctrl+x` to exit, `y` to save, and `enter` to overwrite
the same file.

7. After you have edited the file, run the following command (as the concerto user)
to restart the auto-refresher and have your config changes apply immediately.
```bash
systemctl --user restart concerto-autorefresh
```

## Removing a auto-refreshed feed

This is not necessary, but you should do it if you can spare the time to.
It will stop the auto-refresher from trying to refresh a non-existent feed.

1. Follow the steps 2-4 as above, except with the feed you are trying to remove
instead of a feed you would be trying to add.

2. Remove the number from the specific line, as in, do the opposite of step 5 above.

3. Then, repeat steps 6-7 to apply the configuration immediately.
