
# Email integration

When users report an incorrect block to ISPS, the system sends email notifications to the configured ISP support 
email addresses using individually-generated sender emails.

Replies to the case addresses are processed by a postfix helper script and written to the database.
