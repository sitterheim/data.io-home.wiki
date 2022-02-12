Welcome to the data.io wiki!

data.io has been in development since December 2021 by a professional game developer and database / tools specialist who still remembers the hard-fought battles with Hibernate which was supposed to make things easier, but as any database tool these things are meant to support ENTERPRISE BUSINESS REQUIREMENTS (as in: wayyyy tooooo muuuuch!). 

As a game developer you really only need those "one-to-many" relations, and very rarely a one-to-one or a junction table for a many-to-many and none of the fancy over-the-top database crud (pun intended) that make databases feel like something out-of-this-world for game developers. That includes SQL - I know a lot of us would very happily give up writing SQL entirely if the data is "just there where it's supposed to be" and then it "just gets stored reliably, instantly or when I say so" and you don't have to worry about how to do any of that with SQL anymore!

data.io takes on the task to change the way (game) developers work with databases by being able to seemlessly transform data from one representation / storage format into another, freeing you from the all-too common questions like:
- Should I use a SQL database or JSON or CSV spreadsheet files for my game data?
- How do I correctly set up a junction table?
- Why is SQL giving me these cryptic "syntax error near (" messages?

Just use data.io and see which way lets you best enter and edit your data, and which storage format works best on what platform (hey, UWP, yes, that's on you!). Runtime performance tests are planned so that you can run on the target device to see file sizes, memory usage, loading times and so on using YOUR data.

In the meantime, here's what I have documented this far:
- Database/Code design conventions: https://github.com/sitterheim/data.io-home/wiki/Database-Conventions