There is a `production.log` file on the server that can be used to determine who accessed data at what time.

Here is an example of the line that shows a csv being downloaded:

`I, [2014-11-17T16:28:13.532069 #456]  INFO -- : Started GET "/events/798/attendance.csv" for 172.28.252.10 at 2014-11-17 16:28:13 -0500`

Here is an example of the line that shows a user successfully logging in:

`I, [2014-11-17T16:28:07.905259 #456]  INFO -- : Ticket "ST-955518-SPqMHqPN2ARKAFPQ2izL-cas" for service "https://cardswipr.yale.edu/" belonging to user "csw3" is VALID.`