<h1 style="color:red"><u><b><i>Balaswecha Customization:</h1></u></b></i> <br />
               <h4><u>create temporary file /tmp/foo.po with root privilages:</u></h4><br />
*sudo nano /tmp/foo.po
               <h4><u>add entry:</h4></u><br />
*msgid "Ubuntu Desktop"
*msgstr "Balaswecha"
               <h4><u>Step 2: Build file /tmp/foo.po</u></h4><br />

*cd /usr/share/locale/en/LC_MESSAGES<br />
*sudo msgfmt -o unity.mo /tmp/foo.po <br />
*unity --replace
<center><h1 color="red">Grub Customization: </h1></center><br />
<p>Type the following commands</p><br />
<p>*cd /boot/grub/</p><br />
<p>*nano grub.cfg</p><br />
<p>Now customize your needs</p>