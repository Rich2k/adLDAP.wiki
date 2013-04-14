# adLDAP Developer API Reference

**This documentation relates to version 4.0 branch of adLDAP. Version 4 is not backwards compatible with code written for prior versions. For documentation on versions prior to version 4.0, please visit [this page](http://adldap.sourceforge.net/wiki/doku.php?id=api)**

This API is intended to be an accurate representation of the current version of the class. A great deal of knowledge is involved in the LDAP schema, so we actively encourage people to add to this documentation if you are able to improve it....

Version 4.0 of adLDAP is a complete re-write of the library and is **not** backwards compatible with older versions.  Please take time to read the documentation to see how to use this class.

## Server Requirements

  * [PHP 5](http://www.php.net)
  * [LDAP extensions to PHP](http://www.php.net/ldap)
  * An Active Directory domain controller to connect to, preferably with a user account with domain administrator rights
  * [OpenSSL support in PHP](http://www.php.net/ssl) if you wish to set or change/set passwords on a user account

## Using adLDAP

Read the documentation on [connecting and disconnecting](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_connections) from your domain controller for more information on different ways of calling adLDAP.

1. Copy the contents of the ``src`` folder to your server
2. Edit the [configuring variables](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_configuration) in the class itself if you so wish to
3. From your script add the following code

    require_once(dirname(__FILE__) . '/adLDAP.php');
    $adldap = new adLDAP();

It would be better to wrap it in a try/catch though

    try {
        $adldap = new adLDAP();
    }
    catch (adLDAPException $e) {
        echo $e;
        exit();   
    }

You can alternatively override the configuration when the class is called by specifying an array with the options.

You can call adLDAP as follows ``$adldap = new adLDAP($options);`` where ``$options`` is an array with one or more of the following keys

``accountSuffix baseDn domainControllers adminUsername adminPassword realPrimaryGroup useSSL useTLS recursiveGroups adPort``

See the '[examples](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_examples)' and '[connecting and disconnecting](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_connections)' section for more information

## API Function Reference Guide

### Calling adLDAP

  * [connecting and disconnecting](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_connections)

### Configuration

  * [Configuration Settings](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_configuration)
  * [Configuration Overloading](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_overloading)

### Functions

  * [User Management and Authentication Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_user_functions)
  * [Group Management Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_group_functions)
  * [Folder and Structure Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_folder_functions)
  * [Contact Management Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_contact_functions)
  * [Microsoft Exchange Management Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_exchange_functions)
  * [Computer Information Functions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_computer_functions)

### Error Handling

  * [Error Messages and Exceptions](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_error_handling)

### Active Directory Schema

  * [adLDAP attribute mapping to Active Directory attributes](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_schema)

### Miscellaneous

  * [Examples](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_examples)
  * [Changelog](http://adldap.sourceforge.net/wiki/doku.php?id=api_changelog)
  * [Accented Characters](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_accentedcharacters)
  * [Active Directory Paging Support](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_pagingsupport)