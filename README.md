# writeup-billing-thm


<img width="1130" height="255" alt="image" src="https://github.com/user-attachments/assets/37152cf4-828c-4544-a52c-54d5745aad5e" />

1. First I'm going to boot up the machine and check out the landing page. It looks like a login. Brute forcing is out of scope for this room.

2. Let's start by inspecting the source code to see if we find anything interesting or hidden.

3. I saw a hidden button to create an account. I played around with things to show it, and clicked. I see the urls are formatted in the following way:

   `http://ipaddress/mbilling/#signup`

The page is blank, let's put this to the side and check nmap to see if we can find any additional info. 

<img width="808" height="236" alt="image" src="https://github.com/user-attachments/assets/4e7057de-2736-48a6-9fc0-1f4b7da1f883" />

Ok we did an nmap scan using `sudo nmap -sS -sV ip address` and we found three open services and their versions. we have an SSH port open, an HTTP port open and a mysql port open using mariadb. 

Brute forcing is out of the question with this but I think we might be able to bypass the authentication using sql injection? Let's try that. 

I tried the following 

username: 'admin' or '1'='1
pass: 'admin' or '1'='1

username: ' UNION SELECT 'pass' AS password FROM admins WHERE '1' = '1
pass: pass

username: ' UNION SELECT email FROM emails WHERE '1'='1
pass: pass


<img width="620" height="445" alt="image" src="https://github.com/user-attachments/assets/43a5bd0c-d1ef-4079-9a28-78df5a7d378b" />

This gave me the error that SQL injection was detected

Let's take off the ' and see what happens. 

<img width="444" height="292" alt="image" src="https://github.com/user-attachments/assets/369c401b-413c-46db-b795-c57254bf4e24" />

