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

## Security Validator
SecurityValidator is a utility to check CRUD/FLS permission for certain object or fields.
If there is any violation to the security setting, the error will be report in ValidationResult.
### Sample

<pre>
    public override void beforeInsert(SObject so) {
        PermissionValidator.ValidationResult validationResult = PermissionValidator.validateCRUD('My_Object__c',
                                                                            PermissionValidator.Permissions.P_CREATE);
        if (validationResult.isSuccess()) {
            System.debug('Allowed CREATE');
        } else {
            System.debug('Not allowed CREATE');
        }
    }
</pre>