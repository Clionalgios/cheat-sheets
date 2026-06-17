# Checksums

## Check md5 checksum

```bash
$ md5sum id_rsa
```

## Check md5 checksum with Windows

```PS
PS > Get-FileHash *file* -Algorithm md5
```

*Produit en stdout le checksum du fichier `id_rsa`.*

## Encode string to base64

```bash
$ cat id_rsa |base64 -w 0;echo
```

