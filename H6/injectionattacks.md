# Injection attacks
In this lab you will execute different injection attacks: XSS, SQLi and RCE.

Connect to the lab by opening a new tab and navigating to the given website.

## 1. XSS
Open the XSS section on the website and find the three different XSS flags.

1. **Reflected XSS 1:** Find a vulnerable input field where you can generate a JavaScript pop-up.
2. **Stored XSS:** Open a story and investigate the comment section. Inject a JavaScript pop-up in the comment section.
3. **Reflected XSS 2:** Find the contact form on the XSS website. Inspect the `What can we help with?` field using your browser's developer tools and edit the HTML to inject a JavaScript pop-up.

## 2. SQLi
Open the SQLi section on the website and find the two different SQLi flags.

1. Inject a general SQL injection in the username field so you log in as the first user on the web application.
2. When you are logged in as administrator, look for the available users on the website and find the full username of the jan user. Then log out and execute an SQL injection that lets you log in as the jan user.

## 3. RCE
Open the RCE section on the website and try to execute Linux operating system commands in the vulnerable field.
Try to extract the flag using RCE commands.