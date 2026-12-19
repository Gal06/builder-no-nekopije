# Nočne kopije builderja

Vsaka noč: `noci/kopija-DATUM.tar.enc.delNN`.
Obnova: `cat kopija-DATUM.tar.enc.del* > k.enc && openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass file:KLJUC -in k.enc -out k.tar`
