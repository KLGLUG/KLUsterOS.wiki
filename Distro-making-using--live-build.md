<b>Requirements:</b>
<p>The tools that are required for making an iso are</p>
<ul>
	<li>apt install live-build</li>
	<li>apt install debootstrap</li>
	<li>apt install dh-make devscripts</li>
	<li>apt install git</li>
	<li>apt install po4a</li>
        <li>apt install dh-systemd</li>
</ul>

<b>Process:</b>

<ul>
	<li>git clone http://anonscm.debian.org/git/debian-live/live-build.git</li>
	<li>git clone http://anonscm.debian.org/git/debian-live/live-boot.git</li>
	<li>git clone http://anonscm.debian.org/git/debian-live/live-config.git</li>
	<li>cd live-build</li>
	<li>dpkg-buildpackage -b -uc -us</li>
	<li>cd ..</li>
<br></br>
	<li>cd live-boot</li>
	<li>dpkg-buildpackage -b -uc -us</li>
	<li>cd ..</li>
<br></br>
	<li>cd live-config</li>
	<li>dpkg-buildpackage -b -uc -us</li>
	<li>cd ..</li>
<br></br>
	<li>mkdir -p config/packages.chroot</li>
	<li>cp ../live-boot{_,-initramfs-tools,-doc}*.deb  config/packages.chroot/</li>
	<li>cp ../live-config{_,-sysvinit,-doc}*.deb  config/packages.chroot/</li>
</ul>

<b>Creating the Iso using live-build:</b>
<ul>	
	<li>mkdir myiso ; cd myiso</li>
	<li>lb config </li>
<br></br>

<b><i>Debian Installer Installation:</i></b>
<ul>
	<li>lb config --debian-installer live</li>
	<li>echo "debian-installer-launcher" >> config/package-lists/my.list.chroot</li>
	<li>echo "d-i debian-installer/locale string en_US" \
            >> config/includes.installer/preseed.cfg
	</li></ul>

<b><i>Now installing desktop environment:</i></b>
<ul>
	<li>echo "task-gnome-desktop" > config/package-lists/desktop.list.chroot</li>
	<p>This will install gnome desktop environment, if you want another desktop environment instead of gnome then 
           replace "task-<b>gnome</b>-environment" with other environment name like task-<b>cinnamon</b>-desktop. <br>
	<p><b>Finally building the iso file</b></p>
	<li>lb build</li>
</ul>

<b><i>Installing required tools or pre installed tools:</b></i>
<ul>
	<li>cd live-build/myiso</li>
	<li>chroot chroot</li>
	<p>Now continue installing required tools by using.</p>
	<li>apt install package-name</li>

<b><i>Plymouth Installation:</b></i>
	<li>apt install plymouth</li>
	<li>/usr/sbin/plymouth-set-default-theme --list</li>
	-->Then select the theme shown in the list .
	<li>/usr/sbin/plymouth-set-default-theme _Themename_</li>
</ul>

<b>Testing the Iso</b><br>
	Testing the created Iso either by booting into a usb or in a Virtualbox.<br>
	<b>Virtualbox installation:</b>
<ul>
	<li>apt install virtualbox virtualbox-qt</li>
	<li>virtualbox</li>
</ul>


