Balaswecha Customization:
               create temporary file /tmp/foo.po with root privilages:
*sudo nano /tmp/foo.po
               add entry:
*msgid "Ubuntu Desktop"
*msgstr "Balaswecha"
               Step 2: Build file /tmp/foo.po

*cd /usr/share/locale/en/LC_MESSAGES
*sudo msgfmt -o unity.mo /tmp/foo.po
*unity --replace
