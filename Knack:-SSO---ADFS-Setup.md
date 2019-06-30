Knack supports Active Directory Single Sign On (SSO). Here's how to set it up.

1. As a first step, open a help desk ticket and let them know you’d like to configure ADFS for one of your applications. They will need to provide you with their ADFS metadata, which contains configuration data for completing the setup. At time of writing, that data was available here:
https://sts.austintexas.gov/federationmetadata/2007-06/federationmetadata.xml

2. You will need to locate our self-signed SSL (X.509) certificate for your app. It is stored in 1Password as **Self-Signed x509 SSL Certificates for SAML/ADFS**. Once you've located the certificate, you can continue to Step 3. 

If you need to generate a new certificate (because the current cert has expired, for example), here's how:

1. Visit the [SAML Developer Tools website](https://www.samltool.com/self_signed_certs.php)

2. Complete the certificate form fields as follows:

Common Name: austintexas.gov
Organization: City of Austin
Organization Unit: Austin Transportation
State: Texas
Country: us
Valid From: June 30, 2019
Valid To: June 29, 2020
Issuer: austintexas.gov, City of Austin
Serial Number: 0 (0x0)what claim instead of windowsaccountname

private encryption key and public encryption certificate for your app. 

3. Now you’ll configure the authentication provider in your knack app. Open the Knack builder and navigate to the login page where you want to add ADFS. Click on the Login Form to bring up the editing interface.

4. From the Options tab, click on the link to Add a custom SSO provider. Complete the fields as follows:

**Provider type**: SAML 1.1 or 2.0

**Provider Entry Point**: Use the “EndpointReference” field in the CTM-provided metadata. Currently it is: `https://sts.austintexas.gov/adfs/ls/`

**Issuer**: Use the “xmlns” value from the EntityDescriptor in the metadata. Currently it is: urn:oasis:names:tc:SAML:2.0:metadata

**Identity Provider's certificate**: Find the provider certificate in the metadata under the Signature tag, then the KeyInfo tag, then the X509Certificate tag. You will need to copy the text from the certificate and paste it into the Knack field. Note that you will also need to prepend `-----BEGIN CERTIFICATE-----` and append `-----END CERTIFICATE-----` to the data you paste in the certificate field.

If you can’t figure out which cert to pull from the metadata, just ask CTM directly for their ADFS certificate.

**Private signing certificate**: Leave this blank.

**Decryption private certificate**: Paste your private key from step 2 here.

**Decryption public certificate**: Paste your public certificate from step 2 here.

**Logout URL**: Blank

**Authentication Context**: Blank

**ID Property**: Find the `windowsaccountname` claim assertion in the metadata. You will need to copy/paste the entire URI into the Knack form. Currently it is: `http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname`

That's it; you're done!
