# How to renew the SSL certificates for the Concerto backend site

This prevents the scary "your connection may not be private" that screams at you when you try to access the concerto site the first time.

The basic guideline is as follows:
- Generate a new private key (private key) for the site
- Generate a .csr (certificate signing request) file
- Send the .csr file to the registration authority
- Wait for them to sign it
- Copy the .pem file the registration authority gives you and place it in a place the nginx can find it

## Practical steps

- Go to `secrets/`. There should be a `generate_key_csr.sh` script that you run to generate a new key and signing request.
- Download the file `~/secrets/staging/concerto.csr` onto your computer.
- Send the file you downloaded to the person responsible for the signing (this dotcio for RPI)
- They should send you back a zip file containing a .pem file and some .crt files. Only unzip the .pem file, and upload it to `~/secrets/staging/` (the name doesn't matter)
- Run the script `install_new_pem.sh` from the `~/secrets/` folder. The certificate should be installed.
- Restart nginx by doing `sudo systemctl restart nginx` to make sure the updated certificate takes effect immediately.
- Navigate to `https://concerto-lally.cs.rpi.edu/` to make sure everything is going well.
