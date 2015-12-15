## CRUD for Developers
### Apex Classes do not enforce CRUD
* Why? System Context

### Visualforce Pages do enforce CRUD
* Why? User Context

## Enforcing CRUD in Apex
\<sObject\>.sObjectType.getDescribe()
* isCreateable()
* isAccessible()
* isUpdateable()
* isDeletable()
<pre>
    public Class  MyController {
        public String getmyAccount {
            if (!Account.sObjectType.getDescribe().isAccessible()) {
                return ‘’;
        }   
    }
</pre>

## FLS For Developers
### Apex classes do not enforce FLS
* Why? System Context

## Visualforce pages do enforce FLS
* User mode
