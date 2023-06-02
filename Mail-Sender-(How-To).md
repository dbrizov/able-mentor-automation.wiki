Here I will explain what you need, and how to use the mail_sender.py script to send emails

## Install Python
You need to go to Python's [official site](https://www.python.org/downloads/) and download it.
Download the latest version for your operating system.
The installation is not difficult, just follow the instructions.

## Download the Mail Sender
Go [here](https://github.com/dbrizov/able-mentor-automation/releases),
navigate to the latest version of the mail sender, and download the `mail_sender.zip`.
<br>When you extract it you will see the following files:

![zip_files](https://github.com/dbrizov/able-mentor-automation/assets/3619573/61a3560d-1c47-41c1-ac44-92e7b744af18)

## Configure your Gmail account
Before we configure and use the mail sender, you need to configure the Gmail account you want to send emails with.
### Enable 2-Step Verification
- Go to [https://myaccount.google.com](https://myaccount.google.com)
- You might have more than 1 email, so choose the one you want to configure from the top-right corner

![multiple_emails](https://github.com/dbrizov/able-mentor-automation/assets/3619573/e182e925-e707-43e3-9935-f27e85e2f5e9)

- Go to the **Security** settings on the top-left corner

![security_section](https://github.com/dbrizov/able-mentor-automation/assets/3619573/87026c3b-5d5b-44aa-96dc-885a1ceaefc3)

- Find the **2-Step Verification** section, and follow the instructions to set it up

![2_step_verification](https://github.com/dbrizov/able-mentor-automation/assets/3619573/f62e9230-4791-4194-9718-8956b8afa571)

### Generate app password
In order to authenticate for sending emails, you need to generate an app password that we will lose later in the mail sender setup.
- Go to [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). It will ask you to log in. You must log in with the email you want to send emails with
- When you log in you will see the following screen

![app_password_initial_screen](https://github.com/dbrizov/able-mentor-automation/assets/3619573/80a6abd5-fcfe-47cb-8327-96ab82317309)

- Click on the **Select app** dropdown and choose **Other (Custom name)**

![app_password_dropdown](https://github.com/dbrizov/able-mentor-automation/assets/3619573/d749c711-af8b-4a27-be29-896ce88b61fb)

- Type in **Python** and press the **Generate** button

![app_password_type_in_python](https://github.com/dbrizov/able-mentor-automation/assets/3619573/5d2c5780-97a6-44ba-87a2-782638721db8)

- A new window will show up with a 16-character password. Copy that password, and save it somewhere. If you lose it, you will have to generate a new one

![app_password_generated](https://github.com/dbrizov/able-mentor-automation/assets/3619573/bcc2b501-610e-4d24-b83a-44df0f9ffc1a)

## Sending emails
Finally, we have everything we need to start sending emails.
<br>The mail sender needs 2 things to send emails:
- The `mail_list.csv` file. This is used to configure to whom we want to send emails, and what files to attach to each individual. It is basically a sprite sheet downloaded in a `.csv` (comma-separated values) format. For the sake of the tutorial, we are going to use the following sheet. Keep in mind that it doesn't have to look exactly like this one. We can configure the mail sender to use any sheet.

![sheet](https://github.com/dbrizov/able-mentor-automation/assets/3619573/0e04649e-55d3-45cc-90f8-c386f4299ac5)

- The `mail_sender.xml` file. Here we configure our login credentials, the message and where to look for attachments, and how to read the `mail_list.csv` file

### Configuring the mail_sender.xml
- Open the `mail_sender.xml` with any text editor. It should look like this:

![mail_sender.xml](https://github.com/dbrizov/able-mentor-automation/assets/3619573/c9288f5a-6bec-4d74-b246-47ea27f53c68)

It is pretty much self-explanatory with the exception of the things inside the `<csv></csv>` tag where you might get confused, but I will go through all the settings.

- Here you need to type in your email address and the app password that we generated

```
...
    <login>
        <sender_email>youremail@gmail.com</sender_email>
        <password>yourapppassword</password>
    </login>
...
```

- Here you type in the subject and the body of the message. You also specify the folder in which to look for email attachments. In this case, the folder is called **mail_attachments**, and any attachment files should be placed in there. Which file to attach to each receiver is specified in the sheet that you downloaded as a `mail_list.csv` file.

```
...
    <message>
        <subject>Email Subject</subject>
        <body>
Lorem ipsum dolor sit amet, consectetur adipiscing elit,
sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Dolor sit amet consectetur adipiscing elit pellentesque habitant morbi tristique.
Nisl purus in mollis nunc sed id semper.
Cursus in hac habitasse platea dictumst quisque sagittis purus sit.
Tincidunt eget nullam non nisi est sit amet facilisis.
        </body>
        <attachments_folder_name>mail_attachments</attachments_folder_name>
    </message>
...
```

- Here you specify the name of the `.csv` file that the mail sender is going use, and you specify which are the columns for the receivers' names, emails and file attachments.

```
...
    <csv>
        <file_name>mail_list.csv</file_name>
        <receiver_name_index>1</receiver_name_index>
        <receiver_email_index>2</receiver_email_index>
        <attachment_file_index>3</attachment_file_index>
    </csv>
...
```

You can see that `receiver_name_index = 1`, `receiver_email_index = 2`, and `attachment_file_index = 3`. This means that the **1st** column is the column with the receivers' names, the **2nd** column is the column with the receivers' emails, and the **3rd** column is the column with the receivers' attachment files. We always start to count from **zero**, so the **ID** column is the **0th** column.

![sheet_indexed](https://github.com/dbrizov/able-mentor-automation/assets/3619573/9f129f0e-c679-4b83-90ae-4155f509e750)

**NOTE: Keep in mind that if you don't want to attach files, you need to specify a negative index for the attachment file column - `<attachment_file_index>-1</attachment_file_index>`**

### Running the script
All that is left is to run the script. Open a terminal at the location where the `mail_sender.py` script is located, and run the following command - `python mail_sender.py`. Keep in mind that in the example below I am adding a `--debug` argument to the command, but you must not.

![mail_sender](https://github.com/dbrizov/able-mentor-automation/assets/3619573/36867f61-233d-454f-91c5-c918308177d4)

After the script finishes executing you will find a newly generated `mail_sender.log` file where you can see what happened. If any error occurs, it will also be added to the log. In such a case - contact me. If there were no issues, it should look like this:

```
INFO:root:Sending email to 'xxx00@gmail.com' | Attached file: 'ID-00.pdf'
INFO:root:Sending email to 'xxx01@gmail.com' | Attached file: 'ID-01.pdf'
INFO:root:Sending email to 'xxx02@gmail.com' | Attached file: 'ID-02.pdf'
INFO:root:Sending email to 'xxx03@gmail.com' | Attached file: 'ID-03.pdf'
INFO:root:Sending email to 'xxx04@gmail.com' | Attached file: 'ID-04.pdf'
INFO:root:Sending email to 'xxx05@gmail.com' | Attached file: 'ID-05.pdf'
INFO:root:Sending email to 'xxx06@gmail.com' | Attached file: 'ID-06.pdf'
INFO:root:Sending email to 'xxx07@gmail.com' | Attached file: 'ID-07.pdf'
INFO:root:Sending email to 'xxx08@gmail.com' | Attached file: 'ID-08.pdf'
INFO:root:Sending email to 'xxx09@gmail.com' | Attached file: 'ID-09.pdf'
```
