As soon as OS is loaded, telnet and VNC servers should start.
Then database (e.g. MongoDB server) should start.
Then application should start.

The application should connect to the database immediately, after that run an HTTP server on localhost and finally indicate "load successfull" with LED. If load wasn't successfull, it should not indicate anything.

When I use my browser and go to the page, it should indicate a table with newly registered employees. Obviuosly initialy it should be empty. The page should connect via websocket to receive actual info immediately.

On the frontend part, there should be such routes:

| /                                        | /add                                                     | /view?month&year                    |
|------------------------------------------|----------------------------------------------------------|-------------------------------------|
| table with registered in current session | add new member (pass id and full name should be entered) | view registered in designated month |

As soon as I bring pass to the reader, the read process should be triggered and be written in current session table alongside with date and time. Also it should be written in the archive table in case of power loss.
Now I have the ability of deleting this record. All the actions should be copied to archive table. When I press the big red button, current session table should be cleared. From this point, I have no ability to remove the record.

I need to have the ability of editing the pass table. It should align pass ID with full name. E.g. `{"passId": "214334", "name": "John Doe"}`. It can be more complex - but not has to. I have to view, add, remove or edit any record in this table. When I add a new recoed, passId can be either scanned or entered manually.

I need to have the ability of viewing visitors of the designated month. It should show pass ID, Name, date and time visited.