## Overview

mod_auth_ntlm_winbind is a pretty cool Apache module that will do authentication against Active Directory with NTLM. I'm not a heavy participant in the Samba world, but huge Kudos have to go Tim Potter, Andrew Bartlett, and Ronan Waide (plus other awesome Samba rock stars). This module was originally known as mod_ntlm_winbind, but the name has been changed to be consistent with the Apache module naming scheme.

Samba, Winbind, Kerberos, and Apache must be installed and configured before mod_auth_ntlm_winbind, the mod_auth_ntlm_winbind module will not work without these packages...

## Web Browser Configuration

Both Internet Explorer and Firefox support NTLM authentication out of the box. It should just work for intranet hosts, but you can add other hosts to the security settings:

Internet Explorer: Tools → Internet Options → Security → Local Intranet → Sites
Firefox: about:config → network.negotiate-auth.trusted-uris

Adding trusted hosts can also be done through group policy.

## Getting mod_auth_ntlm_winbind

The source can be downloaded directly from Samba's Subversion repository:

`svn co svn://svnanon.samba.org/lorikeet/trunk/mod_auth_ntlm_winbind mod_auth_ntlm_winbind`

The source can also be taken from the Samba git tree:

`git clone git://git.samba.org/jerry/mod_auth_ntlm_winbind.git `

A web view of mod_auth_ntlm_winbind's git tree can be found at:

http://git.samba.org/?p=jerry/mod_auth_ntlm_winbind.git

## Installing mod_auth_ntlm_winbind

Install the module with:

    autoconf
    ./configure
    apxs2 -DAPACHE2 -c -i mod_auth_ntlm_winbind.c

If the apxs command doesn't work try installing http-devel with the following `yum install httpd-devel` and then re-run the apxs command. I had to do it without the 2 for example `apxs -DAPACHE2 -c -i mod_auth_ntlm_winbind.c` For more information see this post http://sourceforge.net/projects/adldap/forums/forum/500911/topic/4544998.

I personally couldn't get `make install` to work, but I'm not sure why and it possibly works fine for others or has been patched in the latest version.

I used following and it worked fine

`./configure –with-apxs=/u01/httpd/bin/apxs –with-httpd=/u01/httpd/bin/httpd (For above command to work you have to compile httpd with the debug option like ./configure –with-included-apr –with-mpm=worker –prefix=/u01/httpd)`

Add the following to httpd.conf to load the mod_ntlm_winbind module:

`LoadModule auth_ntlm_winbind_module /usr/lib/apache2/modules/mod_auth_ntlm_winbind.so`

Protect your directories with:

    <Directory "/var/www/auth">
      AuthName "NTLM Authentication thingy"
      NTLMAuth on
      NTLMAuthHelper "/usr/bin/ntlm_auth --helper-protocol=squid-2.5-ntlmssp"
      NTLMBasicAuthoritative on
      AuthType NTLM
      require valid-user
    </Directory>

Now you have winbind configured, you add the actual domain groups to the folder using chown/chmod to control permissions.

## Troubleshooting

### winbind client not authorized to use winbindd_pam_auth

You must set the permissions correctly on winbindd_privileged. Samba and winbind both will have problems (and may refuse to run) unless it's set to 750.

`chmod 750 /var/run/samba/winbindd_privileged`

You need to run apache as a user (you can't run it as nobody), and add that user to the group set on winbindd_privileged. DO NOT set the apache user as the user on winbindd_privileged, the permission must come via the group.

In Ubuntu, Apache runs as www-data. Add the www-data user to the group "winbindd_priv".

### Receiving NT_STATUS_INVALID_PARAMETER in the samba log file

Set `KeepAlive to On` in httpd.conf

### Compile process does not produce a .so file

If the compile process doesn't produce the .so file, and you get an error something like below, edit apache's libtool and change the following option to “yes”: build_libtool_libs=no

    cp .libs/mod_auth_ntlm_winbind.so //usr/local/apache2/modules/mod_auth_ntlm_winbind.so
    cp: cannot stat `.libs/mod_auth_ntlm_winbind.so': No such file or directory
    apxs:Error: Command failed with rc=65536 
    .
    make: *** [install] Error 1

