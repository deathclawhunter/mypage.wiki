hackthissite notes

=============================
realistic 10 (Holy Word High School) the key to resolve this puzzle is to guess the rule for admin user name
which can be found in student’s user name

=============================
realistic 11 (BudgetServ Web Hosting) the key to resolve this puzzle is remember perl script has a vulnerability
that you can list the files by feeding the |ls| to their file read API call.

=============================
realistic 12 (Heartland School District): go to student guest book found out where the admin page location is,
and use guest.pl read action to read the admin page perl script, the user name and password is hard coded in it.
What a easy hack. The URL fuzzer does not work on the case.

URL fuzzer is a good tool. Wondering how to write them up by my self

Cookie stealer is up on 

I like firebug too, it gives me ability to change html code on the fly, also analyze the cookies

=============================
realistic 13 (Elbonian Republican Party), again, by guessing the “admin/" exists. It seems
https://www.hackthissite.org/missions/realistic/13/speeches2.php?speech=23 can give us a lot of information.
Found a password on oldsite from previous information. Unfortunately, it is NOT the one. The direction should
be try to exploit https://www.hackthissite.org/missions/realistic/13/readpress.php?release=10000, and read
the php code, see how admin compose their directory, the password.fip contains two hashes, the first one is
username, second one is password. Need to be unhashed. Since by exploit speeches2.php also telling us another
admin page exist in its ASIC code format (Oh man!). Go to that page put username and password, bingo!

=============================
realistic 14 (Yuppers Internet Solutions), the poison null byte seems working for
https://www.hackthissite.org/missions/realistic/14/news.cgi?story=news.cgi%00 .
By inspecting login.html with the same idea we found webpermit folder, which in turn can be inspected by
passing it as a file to news.cgi: story=webpermi%00, I got list of files in that directory. db2.cgi is
very interesting, since it requires administrator authentication.

"Internal Server Error

The server encountered an internal error or misconfiguration and was unable to complete your request.

Please contact the server administrator, admin@hackthissite.org and inform them of the time the error occurred, and anything you might have done that may have caused the error.

More information about this error may be available in the server error log. "

By exploring the website, found interesting log with following indication:

"Updated (09/18/04):Created moderator.cgi, administrator.cgi to manage accounts from home"

After study moderator.cgi code, I recode the id validate code and test it on codepad.org:

my @idchars = split(//, 'kkjjnis');
my ($total, $counter, $char) = (0, 0);
while(defined($idchars[$counter]))
{
$char = $idchars[$counter];
if ($char =~ /[0-9]/)
{
@str = split(//, '0123456789');
$offset = 48;
}
elsif ($char =~ /[A-Z]/)
{
@str = split(//, 'ABCDEFGHIJKLMNOPQRSTUVWXYZ');
$offset = 65;
}
elsif ($char =~ /[a-z]/)
{
@str = split(//, 'abcdefghijklmnopqrstuvwxyz');
$offset = 97;
}
$pos = 0;
while (defined($str[$pos]))
{
if ($char eq $str[$pos])
{
$ascii = ($pos+$offset);
break;
}
$pos++;
}
$total += ($ascii+($total*$counter));
$counter++;
}
print $total;

After less than 20 times guessing, I got "kkjjnis" fall into the valid id range: 

if ($total > 925559 && $total < 927901)
<br> {
<br>  return $total;
<br> }

Now we got to "Welcome to the moderator panel" :-P

Given we got list of file (account names) by accessing story=yweb%00. I tried one by one, luckily
the first one "webguy" is the one. I logged in and to administator panel. Bingo!

=============================
realistic 15 (seculas Ltd.) is a little bit boring. But it taught me what I should do before
I start to test the site: read every single characters in the site pages. Finally, I got the
dictory _backup_ and downloaded the zip file. 
After I read the guide, I realized the decrypt zip file is the first step for me to proceed.
Here is my study of pkcrack. I can directly install it on mac with, and here is the steps:

1. Press Command+Space and type Terminal and press enter/return key.
2. Run in Terminal app:
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
and press enter/return key. Wait for the command to finish.
3. Run:
brew install pkcrack

With pkcrack installed, this is the steps to crack the code:

1. Inspect the zip file to see what is inside the archive without decrypting it.
2. Found index.htm, guess it should be the same as current index.html. Download the main page from
the web site and rename it to index.htm. (Use wget or save page as + html only for firefox)
3. find a zip tool (winace is better) to zip the index.htm and compare the compressed size *inside*
the tool between the one that I zipped and the one inside the encrypted zip file.
4. Once the size match each other (by tuning the encryption parameter, in thise case, normal is good
enough), use extract command to extract both index.htm from plaintext zip and encrypted zip.
5. Now those two size should be exactly 12 bytes different.
6. Then start crack: pkcrack -c index.htm.encrypted -p index.htm.plaintext
7. Wait ...
8. Until I see:

Daviss-MacBook-Pro:Downloads yzheng$ pkcrack -c index.htm.encrypted -p index.htm.plaintext 
Files read. Starting stage 1 on Fri Feb 19 10:43:26 2016
Generating 1st generation of possible key2_1256 values...done.
Found 4194304 possible key2-values.
Now we're trying to reduce these...
Done. Left with 7670 possible Values. bestOffset is 24.
Stage 1 completed. Starting stage 2 on Fri Feb 19 10:43:34 2016
Ta-daaaaa! key0=f23a33d0, key1=106331c0, key2=6fd03c13
Probabilistic test succeeded for 1237 bytes.
Ta-daaaaa! key0=f23a33d0, key1=106331c0, key2=6fd03c13
Probabilistic test succeeded for 1237 bytes.
Stage 2 completed. Starting password search on Fri Feb 19 10:47:04 2016

9. Use zipdecrypt to decrypt the backup.zip

zipdecrypt f23a33d0 106331c0 6fd03c13 backup.zip backup-dec.zip

Way to go!

From the unzipped msgshow.php, I can find a very important file name showmessages.inc.php with a comment:

"under construction, I will devide this into different files soon"

So, the showmessages.inc.php must exist on the website somewhere in some other form, try:

https://www.hackthissite.org/missions/realistic/15/internal_messages/
https://www.hackthissite.org/missions/realistic/15/internal_messages/internal_messages.inc.php
https://www.hackthissite.org/missions/realistic/15/internal_messages/internal_messages.inc
https://www.hackthissite.org/missions/realistic/15/internal_messages/internal_messages.php --- bingo!

Since the internal_messages.php is calling msgauth.php to do authentication check,
it is time to analyze the msgauth.php. Easy to figure out the logic of msgauth.php.
But the tricky part is that msgauth.php is actually accepting the password file
from its parameter. Based on the format of the password file (BTW the password file
is not accessible to me), we need to provide a fake password file that feed to the
msgauth.php so that we can pass the check and set the session variable to OK. Here
is the HTML that I need to compose:

	  <tr style="text-align:center">
	       <td>1</td>
	       <td>admin</td>
	       <td>
			<form method="post" action="msgauth.php">
			        <input type="text" value="Susy Slack," name="msg_password">
			        <input type="text" value="admin" name="msg_username">
			        <input type="text" value="../../index.htm" name="filename">
			        <input type="submit" value="send">
			      </form>
	       </td>
	      </tr>

The index.htm contains the formatted text like: "admin: Susy Slack,", YES!

With the session has been set to OK, go to each message page see all of their
messages. :-)

OK, I see admin_area, another mystery. By reading the guide, I got the path
should be admin_area/shell.php (good to know some folder may not accessible
while the files inside them might be accessiable). Another login page shows,
the key for this page is read the shell.php in my backup.zip. It seems the
script allow user print out the user name that user has provide, what if the
user name is an existing variable? Like: shellPswd_root. This is tricky need
to understand the code. After print it out, it is double MD5 according to the
code. Reverse it online from http://md5.gromweb.com. Got password and login.

The shell give me a lot of file to download, after unzip the downloaded file
found one source code for password verification. chkuserpass.c
Like what the guide is saying, it is a bufferoverflow, even though I calculated
the exact size I shoud exploit 205 (1 byte for is_pass_correct, 4 bytes for
fillstring, 200 for concatenated), but it does not work. Bruteforce it until
225, Bingo!

=============================
realistic 16 (Simple Mail)

This one is tricky, I am not familiar with flash coding. It is really challenging.
First step, download the login.swf (figure out in the index page). Decompile it
from ShowMyCode.com. Found out a config.txt is the key to by pass the authentication
and the target is login to admin.php?auth=true&id=63a4bf12cd.

Second step, by exploring the web site, the most suspecious page is edit profile
all clues from the forum pointing to this page. The guide suggest using wireshark
to capture the packet for analyzing, however my network only connect by HTTPS.
Fortunately, I figured out how to combine the firefox with wget to bypass the
HTTPS rule. Download a firefox cookie exporter add-on, export the cookies once
logged in with proper account on HTS, then export it to cookies.txt. And try
following commnad:

wget --load-cookies ~/Downloads/cookies.txt --post-data "message=pmpmpmpmpm&
curr_email=ceceecececececec&timezone=-12"
http://www.hackthissite.org/missions/realistic/16/edit.php 

The login actually fail due to unknown reason, however, I noticed one comment
in the response:

<!--
This is just for debugging:

Notice: The file "./users/config/config.txt" was saved successfully
-->

./users/config/config.txt is the key to overwrite the config.txt. According to
the flash code we decompiled before. The flash code actually use the config.txt
to load all variables that is going to be used inside the script. Basically,
it gives me ability to overwrite all variable inside the script. And now, the
./user/config/config.txt is a file that I can write legally. Observe the path
relationship we can see if the format is: ./users/${user name}/config.txt, what
if our user name is "..", it becomes ./user/../config.txt, then all our profile
data will be flush to config.txt. After register a user named "..", we can
overwrite the config.txt. So recall the flash code told us the login.swf logic
will check if the authed=true, also it will call auth.php to verify the user/pass.
If you try call auth.php directly, it will print out a authed=false. THAT is
why! This is the format that flash understand. (Reading the article in this
website Bob's super site will give us a lot detail explanation) What if we
set the variables to something like this in our config.txt:

auth_page=config.txt;
-12;
authed=true;

Then try login.swf with vary user name and password. After that there is no
response, no panic. If everything goes smooth, we should try

admin.php?auth=true&id=63a4bf12cd

YES, we are IN! The admin panel.

Aho, the check email is not functional due to privacy issue in this panel.
After checking the guide, I realize this check button is again a swf. Download
it and decompile, answers revealved:

https://www.hackthissite.org/missions/realistic/16/check_email.php?auth=true&
id=63a4bf12cd&email=jenn@simplemail.com

Turns out the guy she was talking to was her brother. :-)


=============================
Application 1

vim the exe and find password string

=============================
Application 2

Use IDA to debug will find out after GetWindowTextW(), there will be several jnz
and jz, just try to change their condition by alter the register value.

=============================
Application 3

It seems it verify the password with server. Just setup a HTTP server locally
and change hosts file to direct to local HTTP server.

Use ipconfig /flushdns to clean dns cache. Also, if verify using browser, need
to clean browser history as well.

Then need to resolve another problem is that the php file call, I am using a
simple HTTP server Fenix, which does not support any dynamic web page. I cannot
create a php to do this. But remember windows does not check the executable
integrity before they get executed. Download a binary editor, search for
"missions/application/app3/auth.php?key=", change this string into something like:
"missions/application/app3/authaphpakeya". And combine with the password I
input: "abcd/", it becomes: "missions/application/app3/authaphpakeyaabcd/".
What is left is just create a index.html in my page folder:

"missions/application/app3/authaphpakeyaabcd/"

in which I put the word "true". The reason it is "true" not "YES" is because
I used the wireshark to sniff the packet for the app3win.exe tranffic. The
system replies "false". If you try in the browser it will be more clear with
the full URL that you captured in the wireshark.

Yes, as simple as that, launch the tempered app3win.exe to access the local
page, bingo!

One tricky thing worth to mention is that if you do it in Windows 10, we need
to run notepad from a administrator initiated shell command console, otherwise
the changes to hosts file will not be able to save.

The binary edit I am using is Frhed. Nice tool.

=============================
Application 4

"Click Me" if you can. This app is easy once, just open it in IDA and search
for rtcVarBstrFromAnsi(), this is only one API draws my attention. You will
find a set of characters from the ANSII code table are telling you the password
is "daytona". :-)

Not very familiar with VB API calls.


=============================
Application 5

This is fairly easy. Just debug with IDA, it compares 4 byes and a time, just
reverse lookup in ASCII code table can crack this password.

=============================
Application 6

This is my first shell execute crack. It is not difficult because the strong
IDA debug function. At the very beginning when I read the decompiled code
part of the program is not decompiled, in binary form. I suspect it is a
shell. Just launch it in IDA and put the breakpoint at the nops, a big
long nops in the decompiled code. The shell code will decode the real code
by XOR EAX, 0BEEFCABEh for you, once the code start to execute, the nice
IDA will ask for fill the instruction in the runtime. Let it do it for you,
the password is just right in front of you. :-P






