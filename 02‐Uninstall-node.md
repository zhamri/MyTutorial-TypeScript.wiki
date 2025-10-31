## Check installed node
```
(base) ~ % nvm ls
->     v22.15.1
default -> 22 (-> v22.15.1)
iojs -> N/A (default)
unstable -> N/A (default)
node -> stable (-> v22.15.1) (default)
stable -> 22.15 (-> v22.15.1) (default)
lts/* -> lts/jod (-> v22.15.1)
lts/argon -> v4.9.1 (-> N/A)
lts/boron -> v6.17.1 (-> N/A)
lts/carbon -> v8.17.0 (-> N/A)
lts/dubnium -> v10.24.1 (-> N/A)
lts/erbium -> v12.22.12 (-> N/A)
lts/fermium -> v14.21.3 (-> N/A)
lts/gallium -> v16.20.2 (-> N/A)
lts/hydrogen -> v18.20.8 (-> N/A)
lts/iron -> v20.19.2 (-> N/A)
lts/jod -> v22.15.1
```

## Uninstall node version 22
```
nvm uninstall 22
```

## Check It has been removed or not
```
(base) ~ % which node
/Users/zhamri/.nvm/versions/node/v22.15.1/bin/node
```
