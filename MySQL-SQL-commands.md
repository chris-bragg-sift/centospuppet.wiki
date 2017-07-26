# MySQL SQL Upsert
Insert into a table if the address does not exist, if it does update the table with the fields following update.

`-- get the list from Stoneys' spreadsheet and run the following queries update where a user exists.`

    INSERT
    INTO
    sm_pp_newsletter_subscriptions VALUES
    (
        UNIX_TIMESTAMP(),
        UNIX_TIMESTAMP(),
        0,
        'email@email.com',
        '',
        '',
        'lunch-beat,tax,extra,connect,sponsor,lms',
        0,1
    )
    ON
    duplicate KEY
    UPDATE
    updated=UNIX_TIMESTAMP(),
    newsletter = 'lunch-beat,tax,extra,connect,sponsor,lms',
    verified='1';`