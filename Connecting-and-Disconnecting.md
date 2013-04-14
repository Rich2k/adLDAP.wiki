## constructor($options=array())

When instantiating adLDAP it will automatically make a connection to your Domain Controller using the settings defined within the class itself, see [configuring variables](http://adldap.sourceforge.net/wiki/doku.php?id=documentation_configuration)

    require_once(dirname(__FILE__) . '/adLDAP.php');
    $adldap = new adLDAP();

The settings can also be overridden when the class is first called by specifying an array with your options.

Called like ``$adldap = new adLDAP($options);`` Where ``$options`` is an array with one or more of the following keys

  * __string__ ``account_suffix``
  * __string__ ``base_dn``
  * __array__ ``domain_controllers``
  * __string__ ``admin_username``
  * __string__ ``admin_password``
  * __boolean__ ``real_primarygroup`` 
  * __boolean__ ``use_ssl``
  * __boolean__ ``use_tls`` 
  * __boolean__ ``recursive_groups``
  * __integer__ ``ad_port``
  * __boolean__ ``sso``

    require_once(dirname(__FILE__) . '/adLDAP.php');
    $adldap = new adLDAP(array('base_dn'=>'DC=domain,DC=local', 'account_suffix'=>'@domain.local'));

## destructor()

adLDAP will NOT automatically disconnect at the end of the script.  There is a need to specifically close your connection unless you need to perform a re-connection

## connect()

Performs a connection to your domain controller.  You should never need to call these functions directly unless you specifically wish to change connection parameters mid-script.

For example

    require_once(dirname(__FILE__) . '/adLDAP.php');
    $adldap = new adLDAP();
    /* Some code here */

    $adldap->close();
    $adldap->setAdminUsername('Admin.User');
    $adldap->setAdminPassword('SomePassword');
    $adldap->connect();
    /* Some code here */

## close()

Disconnect from the domain controller.