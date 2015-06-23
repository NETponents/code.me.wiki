#/api
Method: get

Requires-auth: no

Returns:

    {Status code} API is online. Version: {Build version}

=====
#/api/notifications
Method: get

Requires-auth: yes

Returns:

    {Status code}<info><item type="{ info | error | warning}" title="{Notification title}">{Notification message}</info>

Note: Although there will always be one <code>info</code> tag, there may be multiple <code>item</code> tags. Pagination by date/time is coming soon.

=====