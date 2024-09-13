# How to access the website
After you start `runserver` you can go into the URL `localhost:8000/polls` to access the polls website

# How to vote on poll
There will be question/s on the website and at the question is a link to vote. Just click on the question text.

# How to view results on a poll
There are 2 ways to view result
1. Click "View Results" link below the poll.
2. Vote for a choice in a poll and it will redirect you to the result page of that poll.

# Poll Status
OPEN word below the pollis the status of the poll. <br>
OPEN means it is available for voting. <br>
CLOSED means it is not available for voting. <br>
You shouldn't see "CLOSED" because if it is closed, it will not appear on the poll page anyway.

# How to log out
There is a log out button on the top left of the screen if you have already logged in.

# How to create/edit poll
1. Go to `http://127.0.0.1:8000/admin`.
2. Login with our demo `admin` user or your admin user if you added one.
3. You will see a page containing this section

![image](https://github.com/user-attachments/assets/6f27e0d0-8da4-4734-a5c8-a601701cefbd)

4. Click on the create button at `Questions` if you want to create a new poll.
5. Or Click `Change` to edit the poll that were made.

# How to add/edit users
Do the above step 1-3 and click on `users` <br>
Or you can use command that Django offers.