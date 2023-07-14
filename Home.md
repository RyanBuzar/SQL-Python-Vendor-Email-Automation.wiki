Welcome to the SQL-Python-Vendor-Email-Automation wiki!

You'll find a description of the program [Here](https://github.com/RyanBuzar/SQL-Python-Vendor-Email-Automation/wiki/Program-Functionality).

You'll find a description of the Classes, Variables, Methods, and Functions [Here](https://github.com/RyanBuzar/SQL-Python-Vendor-Email-Automation/wiki/Classes,-Variables,-Methods,-and-Functions).

You'll find the README with some basic legalese [Here](https://github.com/RyanBuzar/SQL-Python-Vendor-Email-Automation/blob/main/README.md).

Thanks for checking out my program! I wrote this program at work to address an issue requiring the attention and focus of a team of more than 8 product analysts manually researching vendor contacts and writing emails to these vendors. The list of vendors is more than 6000 vendors long, each vendor requires at least three contacts. This script was written to help move their focus from researching and emailing to managing the vendors and bringing them into compliance within regulations. 

I wanted to be able to take a systems approach to solve this problem. I specifically used the snowflake-python-connector and the win32com method of using outlook because this would work with our organization's security protocols. Even though these methods may not be the fastest, they were the easiest to employ that required the least amount of red tape.

Now that I have a working prototype, I will take this to our product marketing team for any final suggestions. I suspect they will not want to be CC'd on eery single email and will instead like to have the replies to manage, perhaps with the CS# in the subject. Once I have their approval I will move forward with implementation. I was very excited to see this work!
