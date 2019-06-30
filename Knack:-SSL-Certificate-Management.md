
If you need to generate a new certificate (because the current cert has expired, for example), here's how:

1. Visit the [SAML Developer Tools website](https://www.samltool.com/self_signed_certs.php)

2. Complete the certificate form fields as follows:

- `Common Name`: austintexas.gov
- `Organization`: City of Austin
- `Organization Unit Name`: Austin Transportation
- `State`: Texas
- `Country`: us
- `Valid Days`: 365
- `Email Address`: transportation.data@austintexas.gov
- `Bits to generate the private key`: 1024 bits
- `Digest Algorithm`: SHA512

3. Click the **Generate Self-Signed Certs**

4. Private Key and X.509 cert