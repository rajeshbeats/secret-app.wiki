`#! /bin/bash`

`openssl enc -aes-256-cbc -d -in ${SRCROOT}/SecretApp/Secrets.swift.enc -out ${SRCROOT}/SecretApp/Secrets.swift -pass pass:samplepassword`