It would be pretty easy to create a script to do this.

Here is how to change passwords for logging into the auth page in case you forget your password.
     
     cd /opt/netflix-proxy/auth
     python pbkdf2_sha256_hash.py somepasswordhere

now copy your password hash

     cd db/
     sqlite3 auth.db
     sqlite>UPDATE USERS SET password='yourpasswordhashhere' WHERE Id=1;
     sqlite>.quit